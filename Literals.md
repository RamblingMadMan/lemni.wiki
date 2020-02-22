# Numeric literals

Numeric literals are expressed as an optional minus sign and optional suffix followed by a non-zero digit then a series of digits with an optional decimal point.

```
0xF // hex literal
0c10 // octal literal
0b1011 // binary literal
12 // decimal literal
6.9 // real literal
```

## Rational literals

Rational literals are expressed as 2 non-real numeric literals separated by a forward slash '`/`':

```
1/2 // half
2/3 // two thirds
5/9 // 0.55555...
```

Real literals are also rationals when easily convertible:

```
0.1 // same as 1/10
0.5 // same as 1/2
2.5 // same as 5/2
```

But explicit `numerator/denominator` syntax is encouraged where rationals are expected.

# String literals

String literals are expressed as any characters (or backslash escape sequences) within matching quotation marks:

```
'Hello'
"Yowza\n"
```

# Array literals

Arrays a expressed as a comma separated list of values within square braces:

```
[1, 2, 3, 4, 5] // [4]Nat
```

All values within the array will have the same type; if types are used that are not convertible then the elements will have a sum type:

```
[1, "Hello", (), 3.0] // [4](Real | String | Unit)
```

# Tuple literals

Product/Tuple literals are expressed as a comma separated list of values within parentheses:

```
(69, "Ay yo mane", 4.20)
```

## List literals

Lists are special cases of tuple.

A linked list:

```
(1, (2, (3, (4, ()))))
```

> Linked lists can also be constructed using the `list` function
> `list [1, 2, 3, 4]`

And a binary tree can be represented like so:

```
((1, 2), (3, 4))
```