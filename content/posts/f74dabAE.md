---
title: Designing a database interface with postgres schemas
date: 2025-05-18T04:56:12-03:00
lastmod: 2026-12-17T00:00:00-03:00
author: Willian Nascimento

description: In this post I describe how I designed a database interface using postgres schemas and functions
categories: [Programming]
tags: [English]

draft: false
---

![](/../imgs/Military-Art-Italy-097.jpg)

I'm working on Sisyphus, a highly customizable logbook with analytics tools, and part of the design was defining how the app talks to the database.

I wanted to apply an idea I've been cooking for a while and don't see often in the industry: schemas for separation of concerns, and functions as the contract. The app gets a clear interface and never sees the implementation details, *which is what we do everywhere else, right?*

> Disclaimer: This concept is nothing new, and PostgREST offers a similar solution.

### Database setup
I use four custom schemas, each with one responsibility:
- `core` holds the business tables; the heart of the database.
- `api` holds the interface functions, and is the only schema `app_user` can see.
- `internal` holds utility functions.
- `checks` holds validation functions that return a Boolean, for business rules inside a function or in a check constraint.

The key part is the permissions: `PUBLIC` is revoked from every schema, and `app_user` only gets `USAGE` on `api` and `EXECUTE` on its functions. Since Postgres lets anyone execute a new function by default, `ALTER DEFAULT PRIVILEGES` revokes that too, and grants future `api` functions to `app_user` automatically.

### Functions as the contract
Each resource gets functions for the operations it needs, with every name fully qualified so it's always clear where each piece belongs:

```sql
CREATE OR REPLACE FUNCTION api.create_program(
  p_user_id     UUID,
  p_name        TEXT,
  p_description TEXT
)
RETURNS UUID
LANGUAGE sql
SECURITY DEFINER
SET search_path = ''
AS $$
  INSERT INTO core.program (user_id, name, description)
  VALUES (p_user_id, p_name, p_description)
  RETURNING program_id;
$$;
```

Read functions like `api.get_program` follow the same shape. From the app's side, the whole database is now `SELECT api.create_program(...)` and `SELECT api.get_program(...)`.

And that's it! A clean interface the app consumes from, which doesn't leak implementation details and is safer in production.

A few things to watch:
- `SECURITY DEFINER` runs the function as its owner, which is how it reaches the other schemas. Always pair it with an empty `search_path` ([why](https://www.postgresql.org/docs/current/sql-createfunction.html#SQL-CREATEFUNCTION-SECURITY)).
- Mark reads `STABLE`; writes stay `VOLATILE`, the default.

### Row Level Security
What about row level security? Functions shrink the problem a lot: the app can't write an ad-hoc query, so the only reads that exist are the ones in `api`. Every function takes the acting user's id, resolved by the backend from the session, and filters by it. But that's still a convention. A function that forgets `WHERE user_id = p_user_id` leaks other users' rows, and nothing in the database stops it. RLS is the safety net for that, at the cost of setting the current user on every transaction, so it's the next layer I'd consider.

And that's it! A clean interface the app consumes from, which doesn't leak implementation details and is safer in production.

### Trade-offs
It's not free, though. If all your business rules live in the database, every change is a new migration, and those start to pile up over time. Versioning isn't easier either, as I first assumed: functions can be versioned, but keeping track of them is hard without external tooling to mirror their current definitions.

### Where I landed
Today, with Sisyphus, I split it by how critical and how stable each part is. Parts like payments stay complete and robust in the database, rules included. The business logic for programs, exercises, metrics and the like moved up to the backend, so I can change it fast without a new migration, and for those the database stays anemic with plain CRUD. Either way, the backend still never touches the tables directly.
