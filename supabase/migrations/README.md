# Do not apply these migrations directly

This project now lives in the shared Supabase DB, where all of its objects carry a project prefix
(see `D:/Adnan/projects/shared-db/UNIFIED_DB_PLAN.md`). These files are the **source** that
`shared-db/scripts/build-migrations.mjs` transforms into `shared-db/migrations/*.sql`.

- Change the schema here, then run `node shared-db/scripts/build-migrations.mjs` and `shared-db/scripts/run-all.sh dry|apply`.
- Never run `supabase db push` from this project: it would create unprefixed tables in the shared DB.
