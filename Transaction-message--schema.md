Communication between client and server is based on JSON objects that have to satisfy schema presented below.

### Transaction message schema

```json
{
    "type": "message type",
    "timestamp": 147726346,
    "data": {
        "contains": "any data"
    },
    "error": "optional error message"
}
```

### Required fields:

- **type**: String value that specifies the type of the message. Messages will be identified and processed according to their type on both client and server side.
- **timestamp**: Integer value, seconds that passed since the epoch.
- **data**: Any object that can contain any field with any valid JSON data type.

### Optional fields:

- **error**: String that is present in transaction message payload if an error was produced during processing of the message.
