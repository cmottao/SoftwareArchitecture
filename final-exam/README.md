# Final Exam: Digital Fare Collection System for Public Transport (TuRuta)

**Author:** Cristian Steven Motta Ojeda

**Date:** December 15, 2026

Architectural design of TuRuta, a digital fare collection system for a city bus network. Passengers pay with a contactless card or a QR code, and a validator on each of the 1,200 buses asks TuRuta to approve each trip, with around 25,000 validations per minute at peak hour. The system also integrates an external payment gateway for top-ups and a legacy subsidy system that cannot be modified.

> The diagrams keep the original Spanish labels. The components are: *Monedero* = Wallet, *Recargas* = Top-ups, *Ubicación* = Location, *Subsidios* = Subsidies, *Pasarela de pagos* = Payment gateway, *Sistema legado* = Legacy system.

## Part I — Architectural design

### 1. Component and connector view

![c&c](diagrams/c&c.png)

#### Components

| Name | Type | Responsibility |
|------|------|----------------|
| Commerce, Mobile, Validator | Clients | Top-ups at stores; passenger app (balance, history, next bus, top-up, QR); bus validator (reads the card or QR and reports its GPS position). |
| API Gateway | Orchestration | Single entry point. Authenticates locally: a certificate per device for validators and stores, and a signed token for the app. Routes requests and rate-limits app queries. |
| Wallet (`Monedero`) | Service | Owns the balance, the subsidy category, and the transaction log (trips and top-ups). Approves the trip, calculates the fare, deducts and credits (FR1, FR3, FR4). |
| Top-ups (`Recargas`) | Service | Charges the top-up through the gateway and puts the credit in the queue (FR2). If the gateway does not respond, it checks the payment status later and reconciles daily. |
| Location (`Ubicación`) | Service | Stores the last position of each bus and calculates the next bus for a stop (FR4). |
| Subsidies (`Subsidios`) | Worker | Daily job that reads the legacy export, translates it into the TuRuta model, and updates the category in the Wallet (FR3). |
| Top-ups Queue (`Recargas Queue`) | Broker | Point-to-point queue with persistent messages for the credits. |

#### Connectors

| Connector | Type | Justification |
|-----------|------|---------------|
| Commerce / Mobile / Validator → API Gateway | https, synchronous | A person is waiting for the response (the passenger at the bus door or the user in front of the screen), and the channel goes through public networks. |
| API Gateway → Wallet | http, synchronous | Validation cannot be postponed: the validator needs "approved" or "rejected" right away. |
| API Gateway → Top-ups | http, synchronous | The user or store clerk needs to know immediately whether the gateway approved the payment. |
| API Gateway → Location | http, synchronous | Goes through the gateway to authenticate the validator and avoid fake positions; it is ~120 messages/s and losing one is harmless. |
| Top-ups → Top-ups Queue → Wallet | AMQP, asynchronous | The money has already been charged and the credit cannot be lost; the queue keeps the work if the Wallet is overloaded or unavailable. |
| Subsidies → Wallet | http, synchronous with retries | It runs once a day early in the morning with low volume; a retry is enough and does not justify a queue. |
| Top-ups → Payment gateway | https with timeout and circuit breaker | It is the only interface of the gateway; the timeout keeps its slowness from blocking Top-ups. |
| Subsidies → Legacy system | SOAP / flat file | They are the only interfaces exposed by the legacy system, which cannot be modified. |
| Services → databases | db connection | Each service only accesses its own database (Database per Service). |

#### Constraint compliance

- **DC1:** validation only uses the API Gateway and the Wallet, which already has the subsidy category of each passenger. It never queries the legacy system or the payment gateway at boarding time.
- **DC2:** Top-ups → Top-ups Queue → Wallet is asynchronous over AMQP.
- **DC3:** the payment gateway and the legacy system are «External system» components below the system boundary.

### 2. Architectural style and structural patterns

**Main style: service-based architecture, with asynchronous queue messaging in the flows where nobody waits for the response.** TuRuta has very different loads: 25,000 validations per minute at peak hour versus top-ups, positions, and a daily subsidy load. Splitting the services makes it possible to scale only the Wallet and to keep the payment gateway and the legacy system behind their own services, without affecting validation (DC1). Communication is synchronous only where a person waits for a response; the top-up credit, which can wait but cannot be lost, goes through a persistent queue.

| Pattern | TuRuta problem it solves |
|---------|--------------------------|
| API Gateway | Three types of clients, including 1,200 validators, use a single entry point with centralized authentication verified locally, without adding dependencies to boarding. |
| Message Queue (point-to-point) | Keeps the "credit $X to account Y" work when the Wallet cannot handle it, so a paid top-up is not lost and does not compete with validations at peak hour. |
| Anti-Corruption Layer (Subsidies) | The legacy system only speaks SOAP and flat files and cannot be modified; Subsidies translates its model and isolates the rest of the system. |
| Circuit Breaker (Top-ups → Payment gateway) | If the gateway fails, Top-ups answers quickly with an error instead of piling up blocked requests. |
| Database per Service | Only the Wallet writes balances, which prevents two services from modifying the same money. |

### 3. Deployment view

![deployment](diagrams/deployment.png)

The relevant assignments for the requirements are:

- **Validator on the bus, only as a client:** it has no fare or subsidy rules, so they can change without updating 1,200 devices.
- **Wallet with N replicas across two availability zones, behind a load balancer and with autoscaling:** it is the only component that must handle the peak in real time. If a replica or a zone dies, the load balancer redirects the traffic.
- **Redundant load balancer and gateway:** they are on the boarding path and cannot be a single point of failure.
- **Wallet db with a synchronous replica and a read replica:** the first one avoids losing confirmed charges if the primary goes down; the second one serves balance and history for the app without competing with the charges.
- **3-node broker cluster with persistent queues:** it guarantees that no paid top-up is left without being credited.
- **Top-ups and Location with 2 replicas, Subsidies as an early-morning worker:** they have low volume and are not on the boarding path. The legacy system connects through a VPN from the city hall network (DC3).

## Part II — Reliability

### 4. Quality scenario

| Part | Description |
|------|-------------|
| Source | Validator of a bus on its route, connected through a 4G mobile network. |
| Stimulus | The Wallet deducts the fare and responds "approved", but the response is lost due to a mobile network outage. The Validator gets no response within 1 s and retries the same validation, up to 2 times. It happens in about 1% of validations (around 250 per minute at peak hour). |
| Artifact | Wallet service and its transaction log in Wallet db, through the API Gateway. |
| Environment | Normal operation at peak hour: 25,000 validations/min (~420/s), with N Wallet replicas behind the load balancer. |
| Response | The retry can reach any replica. The Wallet recognizes that the validation was already processed, does not deduct again, and returns the original response. The trip appears only once in the history. |
| Response measure | 0 duplicate charges and 0 lost trips when reconciling the transaction log against the validators' submissions; 99.9% of passengers get a response in ≤ 2 s, including the retry. |

### 5. Weakness and improvement

**Weakness.** The Part I design guarantees that the Wallet is **available** (replicas and load balancer), but not that each transaction is **exact**. The Wallet cannot tell a retry from a new trip: if the response is lost, the load balancer sends the retry to another replica and the passenger pays twice. Top-ups has a similar problem: the approved payment is stored in Top-ups db and the message is published to the queue in two separate steps. If the broker does not respond at that moment, the top-up is paid but not credited, and if the broker delivers the message twice, it is credited twice.

**Improvement.**

- **Idempotency key on the transaction log (tactic: prevent faults).** The Validator generates a unique `transaction_id` (validator + card or QR + timestamp) and reuses it on every retry. In Wallet db this field has a uniqueness constraint and is stored together with the response sent. If a repeated id arrives, the Wallet returns the stored response without charging. Credits use the top-up id in the same way.
- **Transactional Outbox in Top-ups (tactic: transactions).** Top-ups stores the approved payment and the credit message in an outbox table within a single transaction; a relay publishes it to the Top-ups Queue and retries until it receives a confirmation.
- **Retry with exponential backoff (tactic: retry)** in the Validator and in the relay, on top of the existing active redundancy.

**Location in the architecture:** the id is generated by the Validator and checked by the Wallet against Wallet db; the outbox and the relay live inside Top-ups, on top of Top-ups db.

### 6. Tradeoffs

- **Reliability is gained:** both conditions of the statement are met (no trip charged twice or lost), and no paid top-up is left without being credited.
- **Performance is sacrificed:** each validation checks a unique index and writes the response, which adds latency and writes to Wallet db.
- **Evolvability is sacrificed:** the relay, the outbox table, and the deduplication are extra logic that must be maintained and tested.

## Part III — Selected attribute and decisions

### 7. Selected attribute: Performance & Scalability

After Reliability, TuRuta's biggest risk is the peak hour load. 25,000 validations per minute are ~420 per second on average, with bigger bursts when several buses arrive at busy stops at the same time. Each validation is a passenger at the door: if the response is slow, a line forms and the bus is delayed, so a slow validation is equivalent to a failure. Demand is also concentrated in time slots, which requires growing at the peak and shrinking the rest of the day. Security matters, but the real money moves through the external gateway; Interoperability is limited to two integrations that are already isolated.

| Part | Description |
|------|-------------|
| Source | 1,200 validators of the fleet and app users checking balance and history. |
| Stimulus | Validations stay at 420/s for 15 minutes, go up to 850/s for 2 minutes (twice the average), and go back to 420/s. At the same time, the app sends 300 balance and history queries/s. |
| Artifact | Load balancer, API Gateway, Wallet service, and Wallet db. |
| Environment | Peak hour, normal operation, with autoscaling enabled and N initial Wallet replicas. |
| Response | All validations are processed; autoscaling adds Wallet replicas; app queries are read from the read replica and rate-limited at the gateway without affecting validations. |
| Response measure | Validation p95 ≤ 300 ms end-to-end during the burst; 0% of validations rejected due to capacity; new replicas active in < 2 min; app queries with p95 ≤ 1 s. |

**Tactics.**

- **Maintain multiple copies of computations** (Load Balancer pattern): Wallet replicas with autoscaling.
- **Maintain multiple copies of data:** Wallet db read replica for balance and history.
- **Manage demand** (Throttling pattern): the gateway rate-limits app queries, never validator requests, and responds 429 to the excess.

**Tradeoff:** more replicas increase infrastructure **cost**. The read replica introduces **eventual consistency**: the balance and history in the app can lag a couple of seconds. Throttling reduces app **usability** during the peak.

### 8. Conflict between Reliability and Performance

**Concrete point: charge confirmation in the Wallet.** To avoid losing or duplicating trips, the Wallet responds "approved" only after checking the `transaction_id`, writing the deduction and the movement in a single transaction, and receiving the confirmation from the synchronous replica. Each step adds latency to an operation that happens ~420 times per second. It would be faster to respond first and persist later, or to replicate asynchronously.

**Reliability was prioritized.** The statement sets it as the mandatory attribute and defines both a duplicate charge and a lost trip as failures, and responding before persisting opens exactly that window. The cost is tens of milliseconds and fits within the p95 ≤ 300 ms target; it is compensated by scaling the Wallet and offloading reads, not by weakening the guarantee.

### 9. Decision log

| Decision | Discarded alternative | Reason for discarding | Assumed cost |
|----------|-----------------------|-----------------------|--------------|
| **D1.** Top-ups as a separate service; the credit goes through the Top-ups Queue. | The Wallet calls the payment gateway directly, with a bulkhead limiting the threads it uses. | With 25,000 validations/min, a slow gateway would take threads and connections from the same process that validates trips and would degrade boarding (DC1). The bulkhead limits this, but it still shares process, memory, and database. | One more service and a broker to operate; the topped-up balance shows up a few seconds after the payment. |
| **D2.** Subsidies as a worker (Anti-Corruption Layer) that loads the daily file into the Wallet account. | Querying the legacy SOAP service on every validation. | The legacy system cannot be modified or scaled for 25,000 queries/min, and its failure would stop validation (DC1). | Up to 24 h of delay: a newly registered student pays full fare until the next load. |
| **D3.** The trip history comes from the Wallet transaction log, queried on the read replica. | A separate Trips service, fed by events or by a second call from the Validator. | A separate service requires a second step after the charge; if it fails, the passenger paid and the trip is lost. With the log, the trip is stored in the same transaction as the deduction. | Wallet db grows ~3–4 million rows per day: it must be partitioned by date and archived; the Wallet takes on the history queries. |
