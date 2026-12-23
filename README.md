# Ops Queue

An app to add requests, see where each coordinator stands,
and assign them to agents on the basis of skill and capacity.

Built with Next.js, TypeScript and SQLite.


```bash
npm install
npm run dev
```

Then go to http://localhost:3000. To run the tests use `npm test`.

The database (`queue.db`) is created with the seed data the first time you run
The app.

## API

- `GET /api/requests` returns the agents and requests
- `POST /api/requests` adds a request (`title`, `priority`, `skill`, `effortPoints`)
- `POST /api/run` runs the assignment

## Design Notes

I kept it simple in structure. There are two tables, one for agents and one for
Requests. Each request has who it's assigned to, or why it can't be.
I don't store remaining capacity at all, I work it out from the requests allocated to it.

The assignment rules live in `lib/rules.ts`, separate from the database, so
they're easy to test. Unassigned requests are handled by priority, then age,
then ID. Each goes to the skilled agent with the most effort points left, and ties go
to the lowest agent ID.
