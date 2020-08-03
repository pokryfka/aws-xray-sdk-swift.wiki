# XRayLogEmitter

"Emits" segments by logging them using provided logger instance.

``` swift
public struct XRayLogEmitter:​ XRayEmitter
```

## Inheritance

[`XRayEmitter`](./XRayEmitter)

## Initializers

### `init(logger:​encoding:​)`

Creates an instance of `XRayLogEmitter`.

``` swift
public init(logger:​ Logger, encoding:​ XRayRecorder.Segment.Encoding? = nil)
```

#### Parameters

  - logger:​ - logger:​ logger instance.
  - encoding:​ - encoding:​ Contains encoder used to encode `XRayRecorder.Segment` to JSON string.

### `init(label:​encoding:​)`

Creates an instance of `XRayLogEmitter`.

``` swift
public init(label:​ String? = nil, encoding:​ XRayRecorder.Segment.Encoding? = nil)
```

#### Parameters

  - label:​ - label:​ logger label used to create a logger instance.
  - encoding:​ - encoding:​ Contains encoder used to encode `XRayRecorder.Segment` to JSON string.

## Methods

### `send(_:​)`

``` swift
public func send(_ segment:​ XRayRecorder.Segment)
```

### `flush(_:​)`

``` swift
public func flush(_:​ @escaping (Error?) -> Void)
```
