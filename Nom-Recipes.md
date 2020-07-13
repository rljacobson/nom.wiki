# nom Recipes

These are short recipes for accomplishing common tasks with nom.

* [Whitespace](#whitespace)
  + [Wrapper combinators that eat whitespace before and after a parser](#wrapper-combinators-that-eat-whitespace-before-and-after-a-parser)
* [Comments](#comments)
  + [`// C++/EOL-style comments`](#----c---eol-style-comments-)
  + [`/* C-style comments */`](#----c-style-comments----)
* [Identifiers](#identifiers)
  + [`Rust-Style Identifiers`](#-rust-style-identifiers-)
* [Literal Values](#literal-values)
  + [Escaped Strings](#escaped-strings)
  + [Integers](#integers)
    - [Hexadecimal](#hexadecimal)
    - [Octal](#octal)
    - [Binary](#binary)
    - [Decimal](#decimal)
  + [Floating Point Numbers](#floating-point-numbers)

## Whitespace



### Wrapper combinators that eat whitespace before and after a parser

```rust
/// A combinator that takes a parser `inner` and produces a parser that also consumes both leading and 
/// trailing whitespace, returning the output of `inner`.
fn ws<'a, F: 'a, O, E: ParseError<&'a str>>(inner: F) -> impl Fn(&'a str) -> IResult<&'a str, O, E>
  where
  F: Fn(&'a str) -> IResult<&'a str, O, E>,
{
  move |i| {
    delimited(
      multispace0,
      &inner,
      multispace0
    )(i)
  }
}
```

To eat only trailing whitespace, replace `delimited(...)` with `terminated(&inner, multispace0)`. Likewise, the eat only leading whitespace, replace `delimited(...)` with `preceded(multispace0, &inner)`. You can use your own parser instead of `multispace0` if you want to skip a different set of lexemes. 

## Comments

### `// C++/EOL-style comments`

This version does not consume the newline character and returns an output of `()`.

```rust
pub fn peol_comment<'a, E: ParseError<&'a str>>(i: &'a str) -> IResult<&'a str, (), E>
{
  map(pair(char('%'), is_not("\n\r")),
      |_| () // Output is thrown away.
  )(i)
}
```

### `/* C-style comments */`

Inline comments surrounded with sentinel tags `(*` and `*)`. This version returns an output of `()` and does not handle nested comments.

```rust
pub fn pinline_comment<'a, E: ParseError<&'a str>>(i: &'a str) -> IResult<&'a str, (), E> {
  map(
    tuple((
      tag("(*"),
      take_until("*)"),
      tag("*)")
    )),
    |_| () // Output is thrown away.
  )(i)
}
```

## Identifiers

### `Rust-Style Identifiers`

Parsing identifiers that may start with a letter (or underscore) and may contain underscores, letters and numbers may be parsed like this:

```rust
pub fn identifier(i: &str) -> IResult<&str, &str> {
  recognize(
    pair(
      alt((alpha1, tag("_"))),
      take_while(|c: char| is_alphanumeric(c as u8) || c == '_'),
    )
  )(i)
}
```

Let's say we apply this to the identifier `hello_world123abc`.
The first `alt` parser would recognize `hello_world`. The `pair` combinator ensures that `123abc` will be piped to the next `alphanumeric0` parser, which recognizes every remaining character.
However, the `pair` combinator returns a tuple of the results of its sub-parsers. The `recognize` parser produces a `&str` of the input text that was parsed.

## Literal Values

### Escaped Strings

This is [one of the examples](https://github.com/Geal/nom/blob/master/examples/string.rs) in the examples directory.

### Integers

The following recipes all return string slices rather than integer values. How to obtain an integer value instead is demonstrated for hexadecimal integers. The others are similar.

The parsers allow the grouping character `_`, which allows one to group the digits by byte, for example: `0xA4_3F_11_28`. If you prefer to exclude the `_` character, the lambda to convert from a string slice to an integer value is slightly simpler. You can also strip the `_` from the string slice that is returned, which is demonstrated in the second hexdecimal number parser.

If you wish to limit the number of digits in a valid integer literal, replace `many1` with `many_m_n` in the recipes: `many1(one_of("_01"))` becomes `many_m_n(1, 16, one_of("_01"))` for binary numbers having at most 16 bits.

#### Hexadecimal

The parser outputs the string slice of the digits without the leading `0x`/`0X`.

```rust
fn hexadecimal<'a, E: ParseError<&'a str>>(input: &'a str) -> IResult<&'a str,&'a str, E> {
  preceded(
    alt((tag("0x"), tag("0X"))),
    recognize(
      many1(
        one_of("_0123456789abcdefABCDEF")
      )
    )
  )(input)
}
```

If you want it to return the integer value instead, use map:

```rust
fn hexadecimal_value<'a, E: ParseError<&'a str>>(input: &'a str) -> IResult<&'a str, i64, E> {
  map(preceded(
    alt((tag("0x"), tag("0X"))),
      recognize(
        many1(
          one_of("_0123456789abcdefABCDEF")
        )
      )
    ),
    |out: &str| i64::from_str_radix(&str::replace(&out, "_", ""), 16).unwrap()
  )(input)
}
```

#### Octal

```rust
fn octal<'a, E: ParseError<&'a str>>(input: &'a str) -> IResult<&'a str,&'a str, E> {
  preceded(
    alt((tag("0o"), tag("0O"))),
    recognize(
      many1(
        one_of("_01234567")
      )
    )
  )(input)
}
```

#### Binary

```rust
fn binary<'a, E: ParseError<&'a str>>(input: &'a str) -> IResult<&'a str,&'a str, E> {
  preceded(
    alt((tag("0b"), tag("0B"))),
    recognize(
      many1(
        one_of("_01")
      )
    )
  )(input)
}
```

#### Decimal

```rust
fn decimal<'a, E: ParseError<&'a str>>(input: &'a str) -> IResult<&'a str,&'a str, E> {
  recognize(
    tuple((
      one_of("0123456789"),
      many0(one_of("_0123456789")
      )
    ))
  )(input)
}
```

### Floating Point Numbers

The following is adapted from [the Python parser by Valentin Lorentz (ProgVal)](https://github.com/ProgVal/rust-python-parser/blob/master/src/numbers.rs).

```rust
fn float<'a, E: ParseError<&'a str>>(input: &'a str) -> IResult<&'a str,&'a str, E> {
  alt((
    // Case one: 42.
    recognize(
      tuple((
        char('.'),
        decimal,
        opt(tuple((
          one_of("eE"),
          opt(one_of("+-")),
          decimal
        )))
      ))
    )
    , // Case two: 42e42 and 42.42e42
    recognize(
      tuple((
        decimal,
        opt(preceded(
          char('.'),
          decimal,
        )),
        tuple((
          one_of("eE"),
          opt(one_of("+-")),
          decimal
        ))
      ))
    )
    , // Case three: 42. and 42.42
    recognize(
      tuple((
        decimal,
        char('.'),
        opt(decimal)
      ))
    )
  ))(input)
}
```