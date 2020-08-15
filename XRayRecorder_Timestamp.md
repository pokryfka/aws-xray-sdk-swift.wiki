# XRayRecorder.Timestamp

``` swift
public struct Timestamp
```

## Inheritance

`Comparable`, `Encodable`, `Equatable`

## Methods

### `now()`

It's already the past.

``` swift
public static func now() -> Timestamp
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ XRayRecorder.Timestamp, rhs:​ XRayRecorder.Timestamp) -> Bool
```

### `<(lhs:​rhs:​)`

``` swift
public static func <(lhs:​ XRayRecorder.Timestamp, rhs:​ XRayRecorder.Timestamp) -> Bool
```

### `encode(to:​)`

``` swift
public func encode(to encoder:​ Encoder) throws
```
