# Create Module

1. Start by creating a new module for RoxaVN:

```bash
mkdir test-module
cd test-module
npx -p @roxavn/cli roxavn gen module
```

2. The script will scaffold the code base and install necessary libraries. If you want to standardize the codebase with Biome, Commitlint, etc., run the following command:

```bash
npx roxavn gen module convention
```

3. Next, create a `.env` file with the following content to configure the environment. You need to create the database as specified in this file:

```bash
# PostgreSQL connection
DATABASE_URL = 'postgresql://admin:admin@localhost:5432/roxavn'
# Enable SQL query logging
DATABASE_LOGGING = 1
```

4. Create tables in the database:

```bash
npx roxavn-ts migration:up
```

5. Create an admin user and update permissions:

```bash
npx roxavn hook
```

6. Start the server in development mode:

```bash
npm run dev
```

7. Open `http://[DEV_SERVER]/login?ref=%2Fadmin%2Fapps` in the browser and log in with user `admin` and password `admin`

8. You can add existing modules from RoxaVN or third-party developers. For example, add the `@roxavn/module-project` module:

```bash
npm i @roxavn/module-project

# Sync the new module with the current dev environment
npx roxavn sync
```

9. Run migration again to create tables for the `@roxavn/module-project` module:

```bash
npx roxavn-ts migration:up
```

10. Restart the development server:

```bash
npm run dev
```

11. At this point, visiting `http://[DEV_SERVER]/admin/apps` may still not show the new module. This is because `@roxavn/module-project` adds new permissions that must be granted to the admin user. This module provides an install hook script to update admin roles. Simply run the hook:

```bash
npx roxavn hook
```

12. Refresh the `http://[DEV_SERVER]/admin/apps` page, and you should now see the `@roxavn/module-project` module. You can view the new permissions at `http://[DEV_SERVER]/admin/apps/@roxavn@module-user/roles`.

