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

### `beginSegment(name:​context:​startTime:​metadata:​)`

``` swift
override public func beginSegment(name:​ String, context:​ TraceContext, startTime:​ XRayRecorder.Timestamp = .now(), metadata:​ XRayRecorder.Segment.Metadata? = nil) -> XRayRecorder.Segment
```

### `beginSegment(name:​baggage:​startTime:​metadata:​)`

``` swift
override public func beginSegment(name:​ String, baggage:​ BaggageContext, startTime:​ XRayRecorder.Timestamp = .now(), metadata:​ XRayRecorder.Segment.Metadata? = nil) -> XRayRecorder.Segment
```

### `wait(_:​)`

``` swift
override public func wait(_ callback:​ ((Error?) -> Void)? = nil)
```

### `shutdown(_:​)`

``` swift
override public func shutdown(_ callback:​ ((Error?) -> Void)? = nil)
```
