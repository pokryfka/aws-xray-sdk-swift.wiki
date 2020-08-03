# XRayRecorder.TraceID

X-Ray Trace ID used to group `XRayRecorder.Segment`s.

``` swift
public struct TraceID:​ RawRepresentable, Equatable
```

# Trace ID Format

A `trace_id` consists of three numbers separated by hyphens.
For example, `1-58406520-a006649127e371903a2de979`. This includes:​

  - The version number, that is, 1.

  - The time of the original request, in Unix epoch time, in **8 hexadecimal digits**.
    For example, 10:​00AM December 1st, 2016 PST in epoch time is `1480615200` seconds, or `58406520` in hexadecimal digits.

  - A 96-bit identifier for the trace, globally unique, in **24 hexadecimal digits**.

# References

  - [Sending trace data to AWS X-Ray - Generating trace IDs](https:​//docs.aws.amazon.com/xray/latest/devguide/xray-api-sendingdata.html#xray-api-traceids)

## Inheritance

`Equatable`, `RawRepresentable`

## Initializers

### `init?(rawValue:​)`

``` swift
public init?(rawValue:​ String)
```

### `init()`

Creates new `TraceID`.

``` swift
public init()
```

## Properties

### `rawValue`

``` swift
var rawValue:​ String
```
