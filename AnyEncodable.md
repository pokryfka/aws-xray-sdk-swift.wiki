# AnyEncodable

<dl>
<dt><code>!((swift(>=5.1)))</code></dt>
<dd>

``` swift
public struct AnyEncodable:​ Encodable
```

</dd>
</dl>

## Inheritance

`CustomDebugStringConvertible`, `CustomDebugStringConvertible`, `CustomStringConvertible`, `CustomStringConvertible`, `Encodable`, `Encodable`, `Equatable`, `Equatable`

## Initializers

### `init(_:​)`

<dl>
<dt><code>swift(>=5.1)</code></dt>
<dd>

``` swift
public init<T>(_ value:​ T?)
```

</dd>
</dl>

### `init(_:​)`

<dl>
<dt><code>!((swift(>=5.1)))</code></dt>
<dd>

``` swift
public init<T>(_ value:​ T?)
```

</dd>
</dl>

## Properties

### `value`

<dl>
<dt><code>swift(>=5.1)</code></dt>
<dd>

``` swift
let value:​ Any
```

</dd>
</dl>

### `value`

<dl>
<dt><code>!((swift(>=5.1)))</code></dt>
<dd>

``` swift
let value:​ Any
```

</dd>
</dl>

### `description`

``` swift
var description:​ String
```

### `debugDescription`

``` swift
var debugDescription:​ String
```

## Methods

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ AnyEncodable, rhs:​ AnyEncodable) -> Bool
```
