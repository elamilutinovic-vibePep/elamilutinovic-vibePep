# Hi, I'm Ela 👋

I build focused web applications with **Next.js, TypeScript, and Supabase**, and help teams diagnose and resolve security and data-access problems in existing Supabase backends.

My backend work covers Supabase Auth, Row Level Security, PostgreSQL functions and RPCs, Edge Function identity propagation, Storage authorization, and multi-tenant ownership boundaries. I trace request paths and execution context, reproduce issues across identities, and verify fixes against ownership boundaries.

## Core areas

- Next.js, TypeScript, and Supabase application development
- Supabase Auth and authorization context
- Row Level Security design and troubleshooting
- PostgreSQL data modeling, functions, and RPC security
- Edge Function → RPC → PostgreSQL boundaries
- Multi-tenant ownership and data integrity
- Controlled SQL migrations and reproducible verification

## Selected work

### [Supabase Security Labs](https://github.com/elamilutinovic-vibePep/supabase-security-labs)

Reproducible case-study labs covering broken and corrected RLS isolation, user JWT versus `service_role` execution context, Edge and database authorization boundaries, private Storage, and protected membership sources.

### [Supabase Patterns](https://github.com/elamilutinovic-vibePep/supabase-patterns)

Tested patterns for owner-only RLS, authenticated RPC operations, and Edge → RPC → RLS flows, with two-user isolation tests, security-review guidance, and explicit scope limitations.

### [Scrum Rugby Club](https://scrum-rugby.com/)

A bilingual website and admin platform for a fictional rugby club, built with Next.js, TypeScript, and Supabase. The live demo uses fictional club, team, match, event, and news data. The source repository is private.

## Working approach

- Understand the ownership model before writing policies.
- Treat the database as the final authorization boundary.
- Test access rules across at least two identities where ownership boundaries matter.
- Document assumptions, limitations, and verification steps.

## Contact

Portfolio and contact: [vibepep.com](https://vibepep.com)
