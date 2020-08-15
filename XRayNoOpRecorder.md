# XRayNoOpRecorder

No operation `XRayRecorder` used when no recording is required.

``` swift
public class XRayNoOpRecorder:​ XRayRecorder
```

## Inheritance

[`XRayRecorder`](./XRayRecorder)

## Initializers

### `init()`

Creates an instance of `XRayNoOpRecorder`.

``` swift
public init()
```

## Methods

### `beginSegment(name:​context:​metadata:​)`

``` swift
override public func beginSegment(name:​ String, context:​ TraceContext, metadata:​ Segment.Metadata? = nil) -> Segment
```

### `beginSegment(name:​baggage:​metadata:​)`

``` swift
override public func beginSegment(name:​ String, baggage:​ BaggageContext, metadata:​ Segment.Metadata? = nil) -> Segment
```

### `wait(_:​)`

``` swift
override public func wait(_ callback:​ ((Error?) -> Void)? = nil)
```

### `shutdown(_:​)`

``` swift
override public func shutdown(_ callback:​ ((Error?) -> Void)? = nil)
```
