---
okf_version: "0.3"
title: Minerva Outlook add-in
description: Design and local setup of the Outlook add-in that reports suspicious emails to Minerva. Use it to build, review or operate the add-in.
license: MIT
---

# Design

* [Architecture of the Minerva Outlook add-in](architecture.md) - System, components, sign-in, message access, security and platform support of the Minerva Outlook add-in.
* [User flows](user-flows.md) - Every step from opening the add-in to handling the email on the server, including undo, settings and errors.
* [Data model](data-model.md) - Entities, report states and typed data objects of the add-in and its server interface.
* [Server interface](server-interface.md) - What the Minerva backend provides for the add-in: endpoints, session, error format and error catalogue.
* [Examples](examples.md) - Example requests, responses, tokens and errors, with invented data.
* [Microsoft applications](entra-applications.md) - Definition and setup of the two Microsoft Entra applications and their permissions.
* [Data retention](data-retention.md) - How long every kind of collected data is kept, why, how it is deleted, and which GDPR rules apply.

# Development

* [Local setup](local-setup.md) - How to build the local development environment with Vite, React, a NestJS dev server and HTTPS. Written for an agent.

# Decisions and sources

* [Decisions and open points](decisions.md) - What is decided, what is assumed, and what still has to be verified in a test tenant.
* [References](references.md) - All external documentation used for the design, with the purpose of each source.
* [Decision records](adr/) - New decisions, one file each.
* [Releases](releases/) - Release notes, and how a release is published.
