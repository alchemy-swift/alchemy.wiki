# OrderedDictionaryValues

A collection containing the values of the ordered dictionary.

``` swift
public typealias OrderedDictionaryValues<Key: Hashable, Value> = LazyMapCollection<OrderedDictionary<Key, Value>, Value>
```

Under the hood this is a lazily evaluated bidirectional collection deriving the values from
the base ordered dictionary on-the-fly.
