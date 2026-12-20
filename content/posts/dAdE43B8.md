---
title: "Improving a product with AI - part 1: MCP Server"
date: 2026-12-01T03:06:42-03:00
draft: true
---

### The product problem
What am I trying to solve?

### MCP server
Why did I choose an MCP server?
How am I using it?

### Challenges and trade-offs
- auth0 CIMD setup with Cursor
- Together:
    - 20 writes/min per user blocking a complete setup (learned to separate MCP contracts from regular API)
    - 40 lookups when searching exercises in pt/en by MCP instructions (learned to prepare better tooling and instructions)
- Not many users have paid subscription for AI services
- With an MCP connector users have less contact with the product

### What I learned