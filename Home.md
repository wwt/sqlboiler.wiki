## Fork changes

- [Allows generated columns](https://github.com/volatiletech/sqlboiler/issues/941)
- Soon will add [omitempty to JSON fields](https://github.com/volatiletech/sqlboiler/issues/926) since blank is invalid JSON
- In the future may also add a way to specify JSON name generation

## Gotchas

A list of things I've run into while working with sqlboiler:

## An empty list will come back nil

In Go, we can declare a slice a few ways:

```go
var list []int              // list is nil, but behaves like an empty slice
list := []int{}             // list is not nil, it's an empty array
list := make([]int, 100)    // list is length 100
list := make([]int, 0, 100) // list is length 0, capacity 100
```

sqlboiler will always return an empty slice as nil because they are always declared the first way.

The downside to this is in a List handler, we need to check `if list == nil { return []struct{}{} }` for example, otherwise client code will have to handle the null/undefined. Likewise if we use an array column, it will be nil and not an empty slice, even if `default []`.
