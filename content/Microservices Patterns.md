---
title: Microservices Patterns
---

[[Two-phase commit]]

[[SAGA]]

[[Transactional Outbox]]

[[Event Sourcing]]

[[Database per Service]]

##### Unsynchronized Clocks and Ordering Events
time-of-the-day clock in a computer is managed by a quartz crystal and measures time based on the oscillations of the crystal.

This mechanism is error prone, as the crystals can oscillate faster or slower and so different servers can have very different times. The clocks across a set of servers are synchronized by a service called **NTP**. This service periodically checks a set of global time servers, and adjusts the computer clock accordingly.
[Lamport Clock](https://martinfowler.com/articles/patterns-of-distributed-systems/lamport-clock.html)

> Use logical timestamps as a version for a value to allow ordering of values across servers

**Generation clock**
> A monotonically increasing number indicating the generation of the server.


While the [Lamport Clock](https://martinfowler.com/articles/patterns-of-distributed-systems/lamport-clock.html) allows ordering of events, it does not have any relation to the time of the day clock. To bridge this gap, a variation called [Hybrid Clock](https://martinfowler.com/articles/patterns-of-distributed-systems/hybrid-clock.html) is used. The Hybrid Clock uses system time along with a separate number to make sure the value increases monotonically, and can be used the same way as Lamport Clock.

The Lamport Clock allows determining the order of events across a set of communicating servers. But it does not allow detecting concurrent updates to the same value happening across a set of replicas. [Version Vector](https://martinfowler.com/articles/patterns-of-distributed-systems/version-vector.html) is used to detect conflict across a set of replicas.

**Version Vector**

> Maintain a list of counters, one per cluster node, to detect concurrent updates

