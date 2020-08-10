# XRayUDPEmitter.SegmentEncoding

A type representing the ability to encode a `XRayRecorder.Segment` to a String with its JSON representation.

``` swift
public struct SegmentEncoding
```

## Initializers

### `init(encode:​)`

Creates new instance.

``` swift
public init(encode:​ @escaping (XRayRecorder.Segment) throws -> ByteBuffer)
```

#### Parameters

  - encode:​ - encode:​ How to encode a segment  to JSON string.

## Properties

### `` `default` ``

Default encoding of `XRayRecorder.Segment` to JSON string.

``` swift
let `default`:​ XRayUDPEmitter.SegmentEncoding
```

### `encode`

How to encode a segment  to JSON string.

``` swift
let encode:​ (XRayRecorder.Segment) throws -> ByteBuffer
```
