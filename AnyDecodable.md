# AnyDecodable

<dl>
<dt><code>!((swift(>=5.1)))</code></dt>
<dd>

``` swift
public struct AnyDecodable:​ Decodable
```

</dd>
</dl>

## Inheritance

`CustomDebugStringConvertible`, `CustomDebugStringConvertible`, `CustomStringConvertible`, `CustomStringConvertible`, `Decodable`, `Decodable`, `Equatable`, `Equatable`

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
public static func ==(lhs:​ AnyDecodable, rhs:​ AnyDecodable) -> Bool
```
