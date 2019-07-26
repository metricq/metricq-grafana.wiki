These are the public function to communicate with this endpoint.

## `POST` to /search

This will return a list of metrics matching the given criteria.

### Request parameters

#### `target`

> Type: string

This defines a partial metric name, which will be looked up in the database.

The `target` string will be matched against the metric name after every `.`. For example, `target` is `foo`:

| Metric        | Matches |
|---------------|---------|
| foo.bar.power | yes     |
| bar.foo.power | yes     |
| foobar.power  | yes     |
| barfoo.power  | no      |

### Response

A JSON array containing a list of the first 100 matching metric names. For example:

```
[ "foo.bar.power", "bar.foo.power", "foobar.power" ]
```