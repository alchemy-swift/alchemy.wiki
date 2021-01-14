# OrderedDictionarySlice

A view into an ordered dictionary whose indices are a subrange of the indices of the ordered
dictionary.

``` swift
public typealias OrderedDictionarySlice<Key: Hashable, Value> = Slice<OrderedDictionary<Key, Value>>
```
