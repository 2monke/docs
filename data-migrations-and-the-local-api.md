# Data migrations and the Local API: three ways this branch broke one

The price-list data migration (`20261204_190500_migrate_price_list_blocks`)
copied each studio's presented categories into `commissionPricing` blocks. It
was written against the Local API, and in a branch that also deletes the fields
it reads. That made it wrong in three separate ways — worth writing down,
because each one fails differently and only the first is obvious.

## 1. A Local API read cannot see a field you deleted from the config

Payload/Drizzle does not `SELECT *`. It builds the column list by walking the
collection's **field config**:

```
buildFindManyArgs → traverseFields → fields.forEach(...)
  node_modules/@payloadcms/drizzle/dist/find/
```

So after `CommissionSettings.sections` loses `layout`, `heading`, `subtitle` and
`pricesOrder`, `payload.find({ collection: 'commission-settings' })` still
returns the documents — with those four properties simply absent. Every check
like `typeof section.layout === 'string'` is false, every row is skipped, and the
migration reports success having written nothing.

**If you need a column the config no longer declares, read it with raw SQL**
(`db.execute(sql\`...\`)`). At the point this migration runs, the columns still
exist: the drop is `20261205_140000`, five steps later.

## 2. The query is built from *today's* config, including tables from *later* migrations

The same read is generated from the current schema, and the current schema has
a type workflow — stored in `cs_type_workflow_steps`, which is created by
`20261205_150000`. That runs **after** this migration.

On a fresh database the query therefore referenced a table that did not exist
yet:

```
error: relation "cs_type_workflow_steps" does not exist
```

The migration did not fail quietly — it failed the whole chain, so a new
environment could not be provisioned at all. Adding a field to a collection can
retroactively break any earlier migration that reads that collection through the
Local API.

**A migration may only touch collections whose shape is stable at its point in
the chain.** When it cannot, use SQL.

## 3. "It ran on my database" proves nothing about order

The dev database had already run the migration while the fields were selectable,
so its prices pages carried real blocks and everything looked correct. The column
drop came later in the same branch, and the first version of the file ran before
either.

Any migration whose correctness depends on the config, the schema, or another
migration's side effects has to be tested on **a database built from scratch**:

```
createdb artpack_fresh_test
DATABASE_URL=postgres://127.0.0.1:5432/artpack_fresh_test yarn migrate
```

That takes about two seconds and catches all three of the failures above.

## The shape that works

```ts
export async function up({ db, payload }: MigrateUpArgs) {
  const sectionsByTenant = await readPresentedSectionsByTenant(db)  // raw SQL
  const pages = await readPagesInBatches(payload)                   // config-safe field
  ...
}
```

- **Raw SQL for anything deleted or renamed in this branch**, guarded by an
  `information_schema` check so a re-run after the drop reports why it cannot
  write instead of guessing.
- **The Local API only for fields that remain configured** (`pages.blocks`).
- **Batched reads** rather than a silent `limit: 1000` — a cap is a data-loss
  bug for whoever is past it.
- **A pure mapping function** (`groupLegacySections`) so the row→domain rules
  are testable without a database; the spec
  `tests/int/price-list-migration-mapping.int.spec.ts` pins them, including
  Postgres returning `numeric` as a *string*.

## Verification record (2026-12-06)

| scenario | before | after |
| --- | --- | --- |
| fresh DB, full chain | crashed at `20261204_190500` | Done |
| legacy DB, one presented category | never reached | wrote 1 block, correct style/heading/note, un-presented category skipped |
| columns already dropped | — | warns, writes nothing, no crash |

The legacy-DB case was built by running the chain, rewinding the four affected
migration rows, restoring the legacy columns, and inserting a studio + settings +
sections + an empty prices page — the shape a `develop` studio actually has.
