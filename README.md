# CS 230 Portfolio Reflection  
## Draw It or Lose It – Software Design Document

---

## Client Summary and Software Requirements
The client, **The Gaming Room**, requested assistance in expanding their Android-based game, *Draw It or Lose It*, into a scalable web-based application. The objective was to transition from a single-platform mobile experience to a distributed system capable of supporting users across Windows, macOS, Linux, and mobile devices through modern web browsers.

### Key Requirements

- Support multiple teams and players  
- Enforce unique game, team, and player names  
- Ensure only one active game instance exists in memory at any time  
- Operate in a distributed web-based environment  
- Support thousands of concurrent users  
- Provide secure communication  
- Maintain persistent data storage  

The proposed solution implemented a multi-tier client-server architecture hosted on Linux to ensure scalability, security, and long-term growth.

---

## What I Did Well in This Documentation

One of the strongest aspects of my design document was clearly defining the system architecture and platform evaluation. I compared macOS, Linux, Windows, and mobile environments across development requirements, server hosting, and client compatibility. This allowed me to make a justified recommendation for Linux as the primary server platform.

I also explained design decisions related to scalability, distributed systems, memory management, and security. Rather than listing technologies, I justified why each choice was appropriate for a distributed web-based gaming application expected to scale.

---

## How the Design Process Helped During Development

Working through a structured design document clarified architectural decisions before implementation. Defining the three-tier architecture (presentation, application, and data layers) made system responsibilities clear and reduced ambiguity during development.

Planning constraints such as enforcing unique names and maintaining a single game instance using the Singleton pattern guided implementation decisions and prevented structural issues later in development.

---

## One Area I Would Revise and Improve

If I were to revise one section, I would expand the domain model and include additional UML diagrams to visually represent class relationships and system interactions.

Adding sequence diagrams to illustrate client-server communication would improve clarity for both stakeholders and developers.

---

## Interpreting User Needs and Why It Matters

I interpreted the client’s needs by prioritizing scalability, cross-platform compatibility, and system reliability. The Gaming Room wanted to expand beyond Android and support a growing user base, so the design focused on browser-based delivery and centralized server control.

Considering user needs is essential because software must align with business objectives and user expectations. Enforcing unique naming, implementing secure communication, and planning for concurrency ensures usability and system integrity.

---

## My Approach to Software Design and Future Strategies

My approach began with requirement analysis, followed by identifying constraints, evaluating operating platforms, and selecting an appropriate architecture. I applied object-oriented principles and design patterns, including the Singleton pattern, to ensure logical consistency and memory control.

In future projects, I would incorporate additional modeling tools such as UML diagrams, sequence diagrams, and early prototyping. I would also integrate iterative feedback and testing earlier in the process to refine system performance and user experience.

---

This project strengthened my ability to analyze client requirements, design scalable distributed systems, evaluate operating environments, and justify architectural decisions in a professional software engineering context.
