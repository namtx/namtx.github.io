---
title: Consumer-driven Contracts
date: 2023-07-01
tags:
  - microservices
---

#### Source
https://martinfowler.com/articles/consumerDrivenContracts.html

#### Summarize

The article titled "Consumer-Driven Contracts" by Martin Fowler discusses a software development approach called Consumer-Driven Contracts ([[CDC]]). CDC is a technique that helps improve collaboration and compatibility between service providers and service consumers in a distributed system.

The article begins by highlighting the challenges faced when multiple services interact with each other, especially when changes are made to the services. Traditional integration testing often falls short in ensuring that services continue to work together seamlessly.

CDC offers a solution by introducing the concept of contracts between services. Contracts define the expectations of both the service provider and the service consumer, specifying the inputs, outputs, and behaviors of the services involved. Unlike traditional contracts, CDC contracts are focused on the messages exchanged between services.

In CDC, service consumers take the lead by defining their requirements in the form of tests that simulate their interactions with the service provider. These tests, called consumer tests, act as executable specifications for the expected behavior of the service. The service provider, on the other hand, can use these consumer tests as a reference to ensure their service meets the expectations.

The article explains how consumer tests play a crucial role in verifying the compatibility between services. Service providers can run these tests during their development and integration process to ensure that any changes they make do not break the existing contracts with the service consumers. By running consumer tests, providers gain confidence in the compatibility and robustness of their services.

Fowler also discusses the challenges and complexities that can arise with CDC, such as managing contracts across multiple service versions and dealing with the need for backward compatibility. He suggests using tools and techniques, such as Pact, to aid in implementing CDC effectively.

In conclusion, Consumer-Driven Contracts is a valuable approach for managing interactions between services in a distributed system. By emphasizing collaboration and establishing contracts based on consumer expectations, CDC helps ensure compatibility and reduces the risk of breaking integrations when making changes to services.