---
layout: publication
kind: "Journal paper"
title: "Smart Contract Termination in Blockchain Systems: Kill Switches, Emergency Stops, Pausing, and Halting Mechanisms"
tags:
  - blockchain
  - static-analysis
  - abstract-interpretation
venue: "Distributed Ledger Technologies: Research and Practice"
when: "December 15, 2026"
pubdate: "2026/12/15"
authors:
  - Luca Olivieri
  - Luca Pasetto
  - Luca Negrini
  - Pietro Ferrara
projects: lisa
manuscript: "DLTRP26.pdf"
publishername: "ACM"
publisherpage: "https://dl.acm.org/doi/10.1145/3856305"
---

### Abstract

Smart contracts are programs deployed on blockchains that perform and automate operations within a system based on a transactional network and on distributed, decentralized, and tamper-resistant data. In traditional legal contracts, it is common to find termination clauses such as _"Termination by Right"_, _"Rescission by Agreement"_, and _"Rescission by Court"_, which allow parties to end the validity and availability of the contract before its natural fulfillment under certain _safe_ conditions, functioning as a sort of pause, stop, or _"kill switch"_ mechanism. In blockchain systems, however, the notion of _termination_ acquires multiple meanings, not limited only to legal aspects. The introduction of Turing-complete programming languages for smart contracts has shifted the concept of a contract from a purely legal instrument to a more general notion of a computer program. As a result, termination is no longer limited to contractual clauses but also encompasses program termination in the computer science sense, i.e., ensuring that a program halts after a finite number of execution steps (i.e., the _halting problem_). Indeed, smart contracts may execute indefinitely over time and, if persistently available, remain active and potentially executable beyond their intended purpose on the blockchain network, leading to several issues that range from slow performance to a complete denial of service in the worst scenarios, as well as undue or unexpected executions and blockchain states.

In this article, we examine different interpretations of _termination_ and the mechanisms for ensuring them in blockchain systems, discussing existing solutions and drawing inspiration from traditional programming for new strategies adaptable to specific blockchain use cases. The primary aim of this study is to address the gap created by the absence of established standards in this area, as well as the ad hoc and emerging solutions typically proposed by practitioners.
