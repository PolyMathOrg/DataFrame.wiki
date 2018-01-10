DataSeries can be created from an array of values

```smalltalk
series := DataSeries fromArray: #(a b c).
```

By extending the Collection class DataFrame library provides us with a handy shortcut for converting any collection (e.g. an Array) to DataSeries

```smalltalk
series := #(a b c) asDataSeries.
```

By default the keys will be initialized with an interval `(1 to: self size)`. The name of a newly created series is considered empty and set by default to `nil`. You can always change the name and keys of your series using these messages

```smalltalk
series name: 'letters'.
series keys: #(k1 k2 k3).
```