# Array/list functions

## `head xs`

Return the first element in `xs`.

```
head ["yo", "hello", "hey"] // "yo"
```

## `tail xs`

Return all elements except the first in `xs`.

```
tail ["yo", "hello", "hey"] // ["hello", "hey"]
```

## `last xs`

Return the last element of `xs`.

```
last [0, 2, 4, 6] // 6
```

## `init xs`

Return all elements except the first of `xs`.

```
init [0, 2, 4, 6] // [0, 2, 4]
```

## `list arr`

Turn an array of values `arr` into a list of form `a & (a & (.. & Unit..))`.

```
l = list [1, 2, 3, 4] // (1, (2, (3, (4, ()))))
```

## `reverse xs`

Reverse the order of elements in `xs`.

```
reverse [1, 2, 3, 4, 5] // [5, 4, 3, 2, 1]
```

## `reverseList l`

Reverse the order of elements in a list created with `list`.

```
reverseList (list [1, 2, 3, 4]) // (4, (3, (2, (1, ()))))
```

# Higher order functions

## `map f xs`

Map the function `f` to each element of `xs`.

> `f` must be of type `a -> b`.
>
> `xs` must be a product or array type.

```
map (\(x) => x^2) [1, 2, 3, 4] // [1, 4, 9, 16]
```

## `filter f xs`

Apply the functions `f` to each element of `xs` and return the elements where `f` returns `true`.

> `f` must be of type `a -> Bool`.
>
> `xs` must be a product or array type.

```
filter (\(x) => x % 2 == 0) [1, ..., 10] // [2, 4, 6, 8, 10]
```

## `zip f xs ys`

Apply the function `f` pairwise to each element of `xs` and `ys`.

> `f` must be of type `a -> b -> c`
>
> `xs` and `xy` must be product or array types, they may be different types.

```
xs = ["a", "b", "c", "d"]
ys = ["0", "1", "2", "3"]
zip (\(a, b) => a ++ b) xs ys // ["a0", "b1", "c2", "d3"]
```

## `foldl f x xs`

Apply the function `f` to each element of `xs` as well as the previous result, starting with `x`, from the right hand side of `xs` toward the left.

> `f` must be of type `a -> b -> a`
>
> `x` must be usable in an expression of the form `f x (head xs)`
>
> `xs` must be an array or product type

```
sum(xs) = foldl (\(a, b) => a + b) 0 xs

sum [1..5] // 1 + (2 + (3 + (4 + (5 + 0))))
```

## `foldr f x xs`

Same as `foldl` but starting from the left of `xs`.

See `foldl`

```
product(xs) = foldr (\(a, b) => a * b) 1 xs

product [2, 4, 6, 8, 10] // ((((1 * 2) * 4) * 6) * 8) * 10
```
