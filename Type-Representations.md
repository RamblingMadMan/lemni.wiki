Some of the basic types and their low-level representations illustrated in pseudo-C. 

# Fundamental types

## `Unit`

The unit type is represented by an empty struct:

```
struct Unit{};
```

## `Bool`

```
typedef bool Bool;
```

## `Byte`

```
typedef unsigned char Byte;
```

## `Int`/`Nat`

### Sized

```
typedef int16_t Int16;
typedef int32_t Int32;
typedef int64_t Int64;

typedef uint16_t Nat16;
typedef uint32_t Nat32;
typedef uint64_t Nat64;
```

### Arbitrary precision

Arbitrary precision integers are a simple wrapper around GNU MP:

```
struct IntA{
    mpz_t value;
};

struct NatA{
    mpz_t value;
};

// Overload of addition, subtraction, multiplication etc.
```

## `Real`

### Sized

```
typedef float Real32;
typedef double Real64;
```

### Arbitrary precision

Arbitrary precision reals are a simple wrapper around GNU MPFR.

```
struct RealA{
    mpfr_t value;
};

// Overload of addition, subtraction, multiplication etc.
```

## `Ratio`

### Sized

```
struct Ratio32{
    Int16 num;
    Nat16 den;
};

struct Ratio64{
    Int32 num;
    Nat32 den;
};

struct Ratio128{
    Int64 num;
    Nat64 den;
};
```

### Arbitrary precision

Arbitrary precision rationals are a simple wrapper around GNU MP.

```
struct RatioA{
    mpq_t value;
};

// overload or addition, subtraction, multiplication etc.
```

## `String` (UTF-8 and ASCII)

All of the string types are represented as their number of bytes and a pointer to the first byte.

```
struct String{
    Nat64 numBytes;
    const Byte *bytes;
};
```

# Compound types

## `[n]T` - Array T N

Arrays are represented as the number of elements and a pointer to the first element of the array.

```
struct Array T {
    Nat64 n; // will be set to N
    T *ptr;
};
```

## `A : B : C` - Cell A B

```
struct CellABC {
    A first;
    struct CellBC {
        B first;
        C second;
    } second;
};
```

## `Maybe T`

```
struct None{};

struct Maybe T {
    Bool hasValue;
    union {
        T value;
        None none;
    };
};
```

## `A | B | C` - Sum A B C

Sum types are represented as a tagged union.

```
struct Sum A B C {
    Nat32 which;
    union {
        A _0;
        B _1;
        C _2;
    };
};
```

## `A & B & C` - Product A B C

Product types are represented as a structure of all their components.

```
struct Product A B C {
    A _0;
    B _1;
    C _2;
};
```


