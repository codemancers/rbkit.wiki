(Copied from the issue related to this)

## Event types

```c
enum EventType {
  NEW_OBJECT,
  FREE_OBJECT,
  GC_START,
  GC_END_MARK,
  GC_END_SWEEP,
  OBJECT_SPACE_DUMP
};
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

### Message frame for NEW_OBJECT :

When the NEW_OBJECT event is triggered, the object id and the class name
are sent as the payload.

```yaml
{
  event_type: NEW_OBJECT,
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
  event_type: FREE_OBJECT,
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
  event_type: GC_START,
  timestamp: <timestamp in milliseconds>,
}
```

### Message frame for GC_END_SWEEP :

When the GC_END_SWEEP event is triggered, no payload is sent.

```yaml
{
  event_type: GC_END_SWEEP,
  timestamp: <timestamp in milliseconds>,
}
```

### Message frame for OBJECT_SPACE_DUMP :

```yaml
{
  event_type: OBJECT_SPACE_DUMP,
  timestamp: <timestamp in milliseconds>,
  payload: [
    {
      object_id: <OBJECT_ID_IN_HEX>,
      class_name: <CLASS_NAME>,
      references: [<OBJECT_ID_IN_HEX>, <OBJECT_ID_IN_HEX>, ... ],
      file: <FILE_PATH>,
      line: <LINE_NUMBER>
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