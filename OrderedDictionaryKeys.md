# OrderedDictionaryKeys

A collection containing the keys of the ordered dictionary.

``` swift
public typealias OrderedDictionaryKeys<Key: Hashable, Value> = LazyMapCollection<OrderedDictionary<Key, Value>, Key>
```

Under the hood this is a lazily evaluated bidirectional collection deriving the keys from
the base ordered dictionary on-the-fly.
