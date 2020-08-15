# Types

  - [AnyCodable](./AnyCodable)
  - [AnyCodable](./AnyCodable)
  - [AnyDecodable](./AnyDecodable)
  - [AnyDecodable](./AnyDecodable)
  - [AnyEncodable](./AnyEncodable)
  - [AnyEncodable](./AnyEncodable)
  - [XRayRecorder.Config](./XRayRecorder_Config):​
    `XRayRecorder` configuration.
  - [XRayRecorder.Config.ContextMissingStrategy](./XRayRecorder_Config_ContextMissingStrategy):​
    Context missing strategy.
  - [XRayNoOpEmitter](./XRayNoOpEmitter):​
    Implements `XRayEmitter` which does not do anything.
  - [XRayNoOpRecorder](./XRayNoOpRecorder):​
    No operation `XRayRecorder` used when no recording is required.
  - [XRayRecorder](./XRayRecorder):​
    X-Ray tracer.
  - [XRayRecorder.Segment](./XRayRecorder_Segment):​
    A segment records tracing information about a request that your application serves.
  - [XRayRecorder.Segment.ID](./XRayRecorder_Segment_ID):​
    A 64-bit identifier in **16 hexadecimal digits**.
  - [XRayRecorder.Timestamp](./XRayRecorder_Timestamp)
  - [XRayRecorder.TraceID](./XRayRecorder_TraceID):​
    X-Ray Trace ID used to group `XRayRecorder.Segment`s.
  - [XRayRecorder.TraceContext](./XRayRecorder_TraceContext):​
    X-Ray Trace Context propagated in a tracing header.
  - [XRayLogEmitter](./XRayLogEmitter):​
    "Emits" segments by logging them using provided logger instance.
  - [XRayUDPEmitter.Config](./XRayUDPEmitter_Config):​
    `XRayUDPEmitter` configuration.
  - [XRayUDPEmitter](./XRayUDPEmitter):​
    Sends `XRayRecorder.Segment`s to the X-Ray daemon, which will buffer them and upload to the X-Ray API in batches.
    The X-Ray SDK sends segment documents to the daemon to avoid making calls to AWS directly.
  - [XRayUDPEmitter.SegmentEncoding](./XRayUDPEmitter_SegmentEncoding):​
    A type representing the ability to encode a `XRayRecorder.Segment` to a String with its JSON representation.
  - [XRayUDPEmitter.EventLoopGroupProvider](./XRayUDPEmitter_EventLoopGroupProvider):​
    Specifies how `EventLoopGroup` will be created and establishes lifecycle ownership.

# Protocols

  - [XRayNIOEmitter](./XRayNIOEmitter):​
    A `SwiftNIO` `XRayEmitter`.
  - [XRayEmitter](./XRayEmitter):​
    A type representing the ability to emit `XRayRecorder.Segment`.

# Global Typealiases

  - [XRayContext](./XRayContext):​
    X-Ray Trace Context.
