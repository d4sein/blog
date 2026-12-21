---
title: "Improving my product with GenAI - part I: MCP Server"
date: 2026-12-16T03:06:42-03:00
lastmod: 2026-12-16T03:06:42-03:00
author: Willian Nascimento

description: Improving my product with GenAI
categories: [Programming]
tags: [English]

draft: false
---

![Ruined arches of a Roman aqueduct across the countryside](/../imgs/Cole_Thomas_Aqueduct_near_Rome_1832.jpg "The ruined arches of the Aqua Claudia across the countryside. Thomas Cole, *Aqueduct near Rome*, 1832.")

[Sisyphus](https://sisyph.app) is a hobby project of mine that started from a niche problem in fitness: tracking with fully customizable fields and metrics. Most fitness apps give you a fixed list of exercises and fields to log your workouts and measure progress, but intermediate and advanced athletes often have their own way of tracking, and some still log with pen and paper. Sisyphus is my attempt to integrate free-form logging and an app.

The biggest source of drop-off so far with this idea has been the initial setup. Since you define your own exercises, trackers and metrics, the first steps can feel overwhelming, and the learning curve is steep.

To remedy this issue, besides improving the UI, I decided to hand most of the complexity to tools people already use, which could make the experience much smoother. That's where the MCP server comes in.

### MCP server
To be honest, part of why I chose an MCP server was to learn more about it, and I'll talk more about that in the next sections.

The other reason was to avoid investing money prematurely. With an MCP server, the user's own AI subscription pays for the model, so I can offer the experience of a strong model without paying for it. The server is just routes inside the existing API, calling the same code as the app, so each call costs about one database query and there's no second service to maintain.

So here is how it works: access runs on OAuth 2.1, which requires PKCE. The client creates a random secret, sends only its hash when it starts the sign-in, and reveals the secret itself when it asks for the token, so nobody who intercepts the code can use it.

For the user, the setup is very simple. They copy `https://mcp.sisyph.app/mcp` and paste it into a new connector in their AI app. The app then opens a Sisyphus sign-in page, and once the user approves, their AI can act on their behalf. It can read their training and progress, and create or edit programs. I deliberately left deletions out as a safety measure; it can only archive resources.

### CIMD vs DCR
Before any sign-in, the server has to know which client is calling, and AI apps answer that in two ways. With CIMD (Client ID Metadata Document), the client ID is a URL to a document the client hosts, so all users share one identity. With DCR (Dynamic Client Registration), each client registers itself on the fly, and in Auth0 that means a new application for every user. Claude, ChatGPT and most others support CIMD, so connecting them was easy. Cursor, on the other hand, only supports DCR.

One way out was WorkOS, which can act as the MCP sign-in server in front of Auth0. Even on a free tier, it meant another platform to manage, a day or two of work and more to maintain, all for one client. Instead, I created a single application for Cursor by hand in Auth0 and gave Cursor users a snippet to add to their mcp.json with that client ID. It's one extra step for them, but it's one application on my side, however many people connect.

### Agents aren't users
A lesson I learned was that agents don't use an API the way people do. My limit of 20 writes a minute per user was made for someone navigating through the app, but an agent building a 4-day program made one call per new exercise and tracker and hit it halfway, leaving a half-built program. Raising the limit wouldn't work because it only changes the break point, so I separated the MCP contract from the regular API: `create_program` now takes the whole program, new exercises and trackers included, and saves it in one transaction.

One call to create the program didn't make a build cheap, though. Before calling `create_program`, the agent has to find each exercise, and while counting how many calls a typical workout day takes, I found that a single build could still cost up to 45 calls. My own tool descriptions told agents to search each exercise in Portuguese and in English, about 40 lookups for 20 exercises. So I changed the descriptions to tell them to list the exercises once and match the names themselves. I hadn't realized how literally agents will follow the instructions; designing them with purpose seems very important.

### A few problems
The MCP server only helps people who already pay for an AI, and in Brazil that seems to be a small share of users in general. It also moves the setup out of the app, so users have the least contact with my product right when they first see its value.

I also wanted people without an AI subscription to try this without going through all that setup. That's what I'll cover in part II.