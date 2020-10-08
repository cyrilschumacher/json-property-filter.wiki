Welcome to the **json-property-filter** wiki!

## Filter

| Filter    | Source                                                       | Result                                                       |
| --------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `**`      | `{ key1: "value1", key2: "value2", key3: { key4: "value4" } }` | `{ key1: "value1", key2: "value2", key3: { key4: "value4" } }` |
| `key3.**` | `{ key1: "value1", key2: "value2", key3: { key4: "value4" } }` | `{ key3: { key4: "value4" } }`                               |
| `*`      | `{ key1: "value1", key2: "value2", key3: { key4: "value4" } }` | `{ key1: "value1", key2: "value2" }` |
| `key3.*` | `{ key1: "value1", key2: "value2", key3: { key4: "value4" } }` | `{ key3: { key4: "value4" } }`       |
| `key1`      | `{key1: "value1", key2: "value2", key3: { key4: "value4" }}` | `{ key1: "value1" }`           |
| `key3.key4` | `{key1: "value1", key2: "value2", key3: { key4: "value4" }}` | `{ key3: { key4: "value4" } }` |
| `key1`   | `[ {key1: "value1", key2: "value1" }, { key1: "value2", key2: "value2" } ]` | `[ { key1: "value1" } ]`                 |
| `1`      | `[ {key1: "value1", key2: "value1" }, { key1: "value2", key2: "value2" } ]` | `[ { key1: "value2", key2: "value2" } ]` |
| `1.key2` | `[ {key1: "value1", key2: "value1" }, { key1: "value2", key2: "value2" } ]` | `[ { key2: "value2" } ]`                 |