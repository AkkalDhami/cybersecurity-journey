---
title: OSI Model
description: Understand all seven OSI layers, their responsibilities, protocols, and security relevance.
---

> For more details, quizzes, demos, and illustrations, visit the [website version](https://www.akkal.com.np/docs/cybersecurity/module-02/osi-model).

## 1. Seven Layers

The OSI model splits communication into seven jobs.

7 Application, 6 Presentation, 5 Session, 4 Transport, 3 Network, 2 Data Link, 1 Physical

> Top to bottom: All People Seem To Need Data Processing.

## 2. Wrapping and Unwrapping

Each layer adds its own information when sending. The receiver removes it in reverse.

```text
Data -> Segment -> Packet -> Frame -> Bits
```

## 3. Troubleshoot by Layer

| Check                           | Layer   |
| ------------------------------- | ------- |
| Cable or Wi-Fi connected?       | 1       |
| Can you reach the router?       | 2 and 3 |
| Is the port open?               | 4       |
| Does the app respond correctly? | 7       |

_OSI is a learning model. The internet actually runs on TCP/IP, which is the next lesson._
