# Technical Architecture & Governance

## Purpose

This is the entry point for the Technical Architecture and Governance section. It explains what the section covers, lists every page in a sensible reading order, and records who owns and approves changes here.

The goal is simple: anyone who needs to understand how Liongate's systems are built, how they connect, and why certain technical decisions were made should be able to start on this page and find the rest.

---

## Overview

Liongate runs two main systems: a customer-facing website built on Next.js, and an Odoo ERP that handles business operations. Both sit on PostgreSQL and are deployed with Docker Compose. The pages in this section describe that setup from different angles, from the high-level component map down to individual decisions and the approved technology stack.

---

## Pages in This Section

Read them in this order if you are new to the architecture:

1. [System Architecture](Architecture--System-Architecture) starts here. It describes how the systems are built and how they fit together.
2. [Platform System Landscape](Architecture--Platform-System-Landscape) shows the real components and how they connect, with a diagram.
3. [Order Flow](Architecture--Order-Flow) follows an order through the systems, from the website into Odoo.
4. [Architecture Decision Records](Architecture--Architecture-Decision-Records) records the important technical decisions and the reasoning behind them.
5. [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack) lists the approved technologies and the versions they are pinned to.

---

## Ownership

The **Tech Lead** owns this section and approves changes to it. Any change that affects the stack, the system landscape, or a recorded decision should go through a ticket in the [standard format](ProjectManagement--Ticket-Standards) and be approved by the Tech Lead, the same process used for [adding an integration](Overview--Third-Party-Integrations-Directory#adding-a-new-integration).

---

## References

- [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack)
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory)
- [DevOps & Infrastructure](DevOps--Infrastructure)
- [Development Workflow](Development--Workflow)
