# nom Recipes

These are short recipes for accomplishing common tasks with nom.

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
  map(pair(one_char('%'), is_not("\n\r")),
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
use nom::bytes::complete::take_while;
use nom::character::{is_alpha, is_alphanumeric};
use nom::combinator::map;
use nom::sequence::pair;

map(
    pair(
        take_while(|c: char| is_alpha(c as u8) || c == '_'),
        take_while(|c: char| is_alphanumeric(c as u8) || c == '_'),
    ),
    |(a, b)| format!("{}{}", a, b),
)(input)
```

Let's say we apply this to the identifier `hello_world123abc`.
The first `take_while` parser would recognise `hello_world`. The `pair` combinator ensures that `123abc` will be piped to the next `take_while` parser, which recognises every remaining character.
Bow, the `pair` combinator returns a tuple of the results of its sub-parsers, using `map` we apply a function that gives us a proper `String` in return.