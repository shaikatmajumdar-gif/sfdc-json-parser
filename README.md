# sfdc-json-parser
Apex natively supports JSON deserialization, but drilling into deeply nested, untyped JSON payloads quickly turns into a wall of casts to `Map&lt;String, Object>` and `List&lt;Object>`. JSONParse bridges this gap by wrapping every node of a JSON document so you can navigate it with a simple path syntax and extract strongly typed primitive values.
