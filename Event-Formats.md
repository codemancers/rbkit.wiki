Refer issue #11 

## Event types

```yaml
[
  "event_collection",
  "obj_created",
  "obj_destroyed",
  "gc_start",
  "gc_end_m",
  "gc_end_s",
  "object_space_dump",
  "gc_stats"
]
```

## Message frames

Generic message frame is of the format :

```yaml
{
  event_type: <EventType>,
  timestamp: <timestamp in milliseconds>,
  payload: <PAYLOAD> # Optional
}
```

### Message frame for event_collection :

All events are aggregated in the server and sent as the payload of a special
type of event named `event_collection`. The payload will be an array containing
other event messages.

```yaml
{
  event_type: "event_collection",
  message_counter: <incrementing counter>,
  timestamp: <timestamp in milliseconds>,
  payload: [
    {event_type: <EVENT_TYPE>, timestamp: <TIMESTAMP>, payload: <PAYLOAD>},
    {event_type: <EVENT_TYPE>, timestamp: <TIMESTAMP>, payload: <PAYLOAD>}
  ]
}
```

### Message frame for NEW_OBJECT :

When the NEW_OBJECT event is triggered, the object id and the class name
are sent as the payload.

```yaml
{
  event_type: obj_created,
  timestamp: <timestamp in milliseconds>,
  payload: {
    object_id: <OBJECT_ID_IN_HEX>,
    class_name: <CLASS_NAME>
  }
}
```

### Message frame for FREE_OBJECT :

```yaml
{
  event_type: obj_destroyed,
  timestamp: <timestamp in milliseconds>,
  payload: {
    object_id: <OBJECT_ID_IN_HEX>
  }
}
```

### Message frame for GC_START :

When the GC_START event is triggered, no payload is sent.

```yaml
{
  event_type: gc_start,
  timestamp: <timestamp in milliseconds>,
}
```

### Message frame for GC_END_SWEEP :

When the GC_END_SWEEP event is triggered, no payload is sent.

```yaml
{
  event_type: gc_end_s,
  timestamp: <timestamp in milliseconds>,
}
```

### Message frame for OBJECT_SPACE_DUMP :

```yaml
{
  event_type: object_space_dump
  timestamp: <timestamp in milliseconds>,
  payload: [
    {
      object_id: <OBJECT_ID_IN_HEX>,
      class_name: <CLASS_NAME>,
      references: [<OBJECT_ID_IN_HEX>, <OBJECT_ID_IN_HEX>, ... ],
      file: <FILE_PATH>,
      line: <LINE_NUMBER>,
      size: <SIZE>
    },
    ...
  ]
}
```

### Message from GC stats:

```yaml
{
  event_type: "gc_stats",
  timestamp: <timestamp in milliseconds>,
  payload: {
     count:
     heap_user:
     heap_length:
     heap_increment:
     ...
  }
}
```