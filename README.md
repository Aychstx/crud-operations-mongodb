# CRUD Operations using MongoDB

Create, read, update and delete operations on a document collection, with the MongoDB design explained.

**Live demo:** https://aychstx.github.io/crud-operations-mongodb/

> This is an interactive demo of the project concept, built as a single HTML file. Sample data is labelled as sample; it does not claim live clients or measured results.

## Features

- Full CRUD: create, search/read, edit/update and delete documents
- Live MongoDB-style JSON view of the collection, including `_id` fields
- Browser-local persistence (localStorage) for the demo — no server data
- MongoDB mapping: `insertOne`, `find`, `updateOne`, `deleteOne` explained beside the UI

## MongoDB design

In production this demo maps to a MongoDB collection (for example `records`) where each document carries a unique `_id` plus flexible fields such as `name`, `course` and `status`. Create uses `insertOne`, read/search uses `find` with field filters (backed by indexes on frequently queried fields), update uses `updateOne({ _id }, { $set: {...} })`, and delete uses `deleteOne({ _id })`. A full-stack build would place an API layer (for example Node.js/Express or Next.js route handlers) between the browser and MongoDB, with validation, authentication and role-based access — the browser would never talk to the database directly.

## Built by

**Ayesha Qaisar — Web Developer, Researcher, Mentor.** I build full-stack websites and web applications: front end, back end, database and deployment.

## Want a custom version?

A custom version can be designed around your business, institution or studies — with your own data, workflows, branding and a production back end.

- Website: https://ayeshaqaisar.aychstx.workers.dev
- Email: aychstx@gmail.com
