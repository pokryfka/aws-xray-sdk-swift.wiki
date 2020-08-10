# XRayLogEmitter

"Emits" segments by logging them using provided logger instance.

``` swift
public struct XRayLogEmitter:​ XRayEmitter
```

## Inheritance

[`XRayEmitter`](./XRayEmitter)

## Initializers

### `init(logger:​)`

Creates an instance of `XRayLogEmitter`.

``` swift
public init(logger:​ Logger)
```

#### Parameters

  - logger:​ - logger:​ logger instance.

### `init(label:​onlyErrors:​)`

Creates an instance of `XRayLogEmitter`.

``` swift
public init(label:​ String? = nil, onlyErrors:​ Bool = false)
```

#### Parameters

  - label:​ - label:​ logger label used to create a logger instance.
  - onlyErrors:​ - onlyErrors:​ if `true`, only errors are logged.

## Methods

### `send(_:​)`

``` swift
public func send(_ segment:​ XRayRecorder.Segment)
```

### `flush(_:​)`

``` swift
public func flush(_ callback:​ @escaping (Error?) -> Void)
```

### `shutdown(_:​)`

``` swift
public func shutdown(_ callback:​ @escaping (Error?) -> Void)
```
