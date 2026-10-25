# Concepts

| Word | Meaning |
|---|---|
| **Connection** | A saved, named way to reach one data source. Its name can change; Queries find it by a hidden id. |
| **Access Mode** | What a Run may do: **Read** (look only), **Dry** (writes run, then are rolled back) or **Write** (changes are kept after you confirm). New Connections start on Read. |
| **Schema** | The structure TsPad reads from the data source: its Sources and their fields. |
| **Source** | A queryable thing in the Schema: a table or view. |
| **Source Type** | The TypeScript type TsPad derives for a Source. It types Queries by default. |
| **Shape** | A type you declare to view a Source more narrowly. Every field must be a real field of the Source. |
| **Shape Library** | The Shapes of one Connection, in scope for every Query on it. |
| **Query** | A TypeScript snippet you write and run against one Connection. Saved as a plain `.ts` file. |
| **Run** | One execution of a Query. It can be stopped at any time. |
| **Dump** | A value shown in the results pane. |
| **Row Limit** | The cap on rows fetched when a Query doesn't say how many; load more on demand. |
| **Profile** | A separate workspace (Work, Hobby, …) with its own Connections, Queries and settings. |
| **Shared Query** | A Query that appears in every Profile. |
| **Assistant** | An AI program that uses TsPad through MCP. See [[Assistants]]. |

## A first Query

```ts
await sql('notes').findMany({ where: { body: { contains: 'hello' } } });
```

`findMany` without `orderBy` sorts by the primary key. Raw SQL: ``await sql.execute`…` `` with every `${value}` bound as a parameter.
