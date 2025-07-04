# Create Migration

1. Automatically generate a migration from the `job` scope:

```bash
npx roxavn-ts migration
```

The migration will be created in the `src/server/migrations` directory.

2. Run the migration to create tables for the entity in the database:

```bash
npx roxavn-ts migration:up
```

After running the command, the script will automatically synchronize types with the database tables. You can verify them in the `.web/schemas` directory.

3. If the database schema changes later, you can manually re-sync the types:

```bash
npx roxavn sync -d
```

4. If an error occurs, you can revert the latest migration:

```bash
npx roxavn-ts migration:revert
```

