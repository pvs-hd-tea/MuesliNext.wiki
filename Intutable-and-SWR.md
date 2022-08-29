# Intutable

The backend located in src/backend is based on the open source [Intutable](https://gitlab.com/intutable) project with the following plugins:
* @intutable/database,
* @intutable/project-management: for Database manipulation
* @intutable/http: for exposing the backend as rest-api
* custom web-app-gen plugin for missing functionality (e.g. initialization)

In order for the database plugin to work we spin up a dockerized version of PostgresDB (located in src/database) which listens on the default port (5432) for requests

## Initialization
To initialize custom tables we need to add an appropriate definition in src/backend/web-app-gen-plugin/example/schema.ts e.g.

```ts
export const EXAMPLE: TableSpec = {
  name: "example",
  columns: [
    {
      baseColumn: {
        name: "_id",
        type: ColumnType.increments,
        options: [ColumnOption.primary],
      },
      attributes: {
        displayName: "ID",
        _cellContentType: "number",
      },
    },
    {
      baseColumn: {
        name: "number",
        type: ColumnType.integer,
      },
      attributes: {
        displayName: "Number",
        userPrimary: 1,
        _cellContentType: "number",
      },
    },
    {
      baseColumn: {
        name: "string",
        type: ColumnType.string,
      },
      attributes: {
        displayName: "String",
        _cellContentType: "string",
      },
    },
    {
      baseColumn: {
        name: "boolean",
        type: ColumnType.boolean,
      },
      attributes: {
        displayName: "Boolean",
        _cellContentType: "boolean",
      },
    },
  ],
  joins: [],
};
```

is the definition for an example table with columns: number, string, boolean. We also can define example data like:

```ts
export const EXAMPLE_DATA = [
  {
    number: 1,
    string: "foo",
    boolean: true,
  },
  {
    number: 42,
    string: "bar",
    boolean: false,
  },
];
```

We also need to load our definitions in src/backend/web-app-gen-plugin/example/load.ts

```ts
//...
// create table
example = await createTable(core, adminId, project.id, EXAMPLE);
//...
// load example data into table
await Promise.all(
    EXAMPLE_DATA.map((r) =>
      core.events.request(insert(example.baseTable.key, r))
    )
  );
```

Now the web-app-gen will be initialized with an example table with example data.
**Note** that the initialization is just done the first time the database is started.
To reinitialize the database run `npm run reset-db` to delete the old data.

To add custom plugin functions follow [the official intutable documentation](https://intutable.gitlab.io/)

# SWR

SWR is a framework to turn rest-api requests into react webhooks
from [https://swr.vercel.app/](https://swr.vercel.app/):

> SWR is a strategy to first return the data from cache (stale), then send the fetch request (revalidate), and finally come with the up-to-date data.

## Example useGetTableByID
useTables located in src/api/hooks/useGetTable.ts:

```ts
/**
 * Hook to get a table by id from the server
 * @param {number} id - number - The ID of the table you want to get
 */
export function useGetTableByID(id: number) {
  const options: FetcherOptions = {
    url: `request/project-management/getTableData`,
    body: {
      sessionID: "Session",
      id,
    },
  };
  const { data, error } = useSWR(options, fetcher, { refreshInterval: 60000 });

  return {
    table: data,
    isLoading: !error && !data,
    isError: error,
  };
}
```
is then used in a react component like:

```ts
const { table, isLoading, isError } = useGetTableByID(tableID);
```

note that fetcher is just a wrapper around the classic fetch api
for more information check [https://swr.vercel.app/](https://swr.vercel.app/)