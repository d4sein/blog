---
title: Migrating a React app to TypeScript without blocking the roadmap
date: 2023-05-07T19:29:57-03:00
lastmod: 2026-12-16T17:59:00-03:00
author: Willian Nascimento

description: Migrating a React app to TypeScript without blocking the roadmap
categories: [Programming]
tags: [English]

draft: false
---

Shipping changes to our React app at work had become risky. Feature releases were regularly followed by regressions, and tasks would sit in QA for a long time. The code had grown without clear boundaries or types, so it was hard to know what a change would affect before it shipped.

It was clear to me these were symptoms of an unreliable codebase, not of the people working on it. So, where to even start?

I approached this problem with two missions:
1. Improve codebase reliability.
2. Define the development process going forward.

#### Code reliability
I started by proposing an incremental migration of the React app to TypeScript. This would add static type checking, catching mismatched props, missing data and more, all at compile time. It'd be a **huge** improvement, but also a big commitment. We ran the migration locally and tested everything before presenting the solution, and making it incremental was fundamental to our success.

The second step was giving the code a structure that matched the business. I introduced domain-driven design and split the app into three layers: Domain (models, DTOs, views and mappers), Infrastructure (API repositories and utils) and Application (React screens and hooks). Each screen got a `Screen.tsx` for the markup and a `ScreenService.tsx` hook to orchestrate the flow, so logic stopped leaking into components.

The trickiest part was handling the same data in different shapes. View types hold loose user input, DTOs are the contract with the backend, and domain types are only valid once checked. With a unique symbol, a domain object could only be built through its `create` function, so invalid data couldn't slip through by accident. Shared request and error handling went into a single base API class, which removed a lot of copy-paste.

The trade-off: more data layers meant more types and mappers to keep in sync, even for simple features.

#### Development process
Stopping feature work for a rewrite was never an option, so I defined a process the team would follow from then on. New features were written in TypeScript on the new structure. Existing code was migrated whenever someone had to change it. Either way, every change shipped with new tests. This kept each step small and shippable on its own, and the codebase got a little safer with every release instead of waiting for a big-bang rewrite.

I worked with the frontend team throughout the migration to define the project structure and how we'd apply DDD, and I made the final calls on those decisions.

#### Results
Escalated bugs dropped by around 85% in the 6 months after the first release, and because the migration happened incrementally, the roadmap never had to stop for it.

It was an extremely enriching and rewarding experience, and I'd encourage other teams to try it!