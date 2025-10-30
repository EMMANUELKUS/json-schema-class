# JSON Schema Class

## Files

| Filename | Function | 
|----------|----------|
| settings.json | this is the VS Code folder settings file, it contains the link between the data and the schema |
| data/test.json | this is where we have the JSON data | 
| schemas/test.json | this is the schema and it contains the shape of the objects expected in the JSON data |  

## Schema

The test schema in this repository only allows an object to be represented in the JSON data.

The object is expected to have only 4 properties:

| Property | Data Type | Allowed Values |
|:---------|:---------:|:---------------|
| purpose  | string    | "Food", "Electricity", "Medical", "Starlink", "Charcoal", "Hygiene", "Football"       |
| amount   | string    | Any string or numbers|
| date     | string    | Any string or numbers|
| explanation | string | Any string    |
| paid     | boolean   | false, true   |
