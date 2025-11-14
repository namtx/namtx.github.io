---
title: "K8S Infrastructure at Medium"
date: "2023-02-26"
tags:
  - k8s
  - infrastructure
---

Source: https://medium.engineering/kubernetes-infrastructure-at-medium-d9e2444932ef

### Why?
- Not reinvent the wheel
- scaling
- bin-packing
- self-healing
- rollout
- rollbacks

### How?

![[Pasted image 20230226001305.png]]

- production infrastructure is spread across four AZs in four unique k8s clusters.
- the ability to ship traffic across AZs when needed via some in-house tooling.
- Gradual rollout of infrastructure changes across production
- choose [Istio](https://istio.io/) as the service mesh.\

### Configuration and Management
- [Terraform](https://www.terraform.io/)
- https://github.com/deliveryhero/helm-charts/tree/master/stable/cluster-overprovisioner and pod preemption
