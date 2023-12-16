# Endpoints

## /15/nice

Implemented Dec 15, 2023

### POST

#### Input

`application/json`:

```rs
{ "input": String }
```

An input string containing a password to test against the following critera:

- Does it contain 3 or more vowels?
- Does it have at least one letter repeated twice in a row?
- Does it not contain the patterns 'ab', 'cd', 'pq', or 'xy'?

#### Output

200 OK
`application/json`:

```rs
{ "result": "nice" }
```

A JSON Object with the key 'result' and the string "nice" if the string meets the following criteria:

- Does it contain 3 or more vowels?
- Does it have at least one letter repeated twice in a row?
- Does it not contain the patterns 'ab', 'cd', 'pq', or 'xy'?

400 Bad Request
`application/json`:

```rs
{ "result": "naughty" }
```

A JSON Object with the key 'result' and the string "naughty" if the string does not meet all of the following criteria:

- Does it contain 3 or more vowels?
- Does it have at least one letter repeated twice in a row?
- Does it not contain the patterns 'ab', 'cd', 'pq', or 'xy'?

## /15/game

Implemented Dec 15, 2023

### POST

#### Input

`application/json`:

```rs
{ "input": String}
```

An input string containing a password to test against the following criteria, in order:

1. Is the password 8 or more characters?
2. Does the password contain upper and lower case letters, and digits?
3. Are there at least 5 digits in the password?
4. Is the sum of the discrete integers in the string 2023?
5. Does the password contain j, o, and y in that order and with each letter occuring no more than once?
6. Does the password have a 3-length palindrome?
7. Does the password contain a unicode character from the following blocks?:
   - Miscellaneous Mathematical Symbols B
   - Supplemental Mathematical Operators
   - Miscellaneous Symbols and Arrows
8. Does the password contain at least one emoji?
9. Does the SHA256 hash of the password end with the character `a`?

#### Output

200 OK
`application/json`:

```rs
{
	"result": "nice",
	"reason": "that's a nice password"
}
```

A password is "nice" if it successfully passes all of the following criteria, in order:

1. Is the password 8 or more characters?
2. Does the password contain upper and lower case letters, and digits?
3. Are there at least 5 digits in the password?
4. Is the sum of the discrete integers in the string 2023?
5. Does the password contain j, o, and y in that order and with each letter occuring no more than once?
6. Does the password have a 3-length palindrome?
7. Does the password contain a unicode character from the following blocks?:
   - Miscellaneous Mathematical Symbols B
   - Supplemental Mathematical Operators
   - Miscellaneous Symbols and Arrows
8. Does the password contain at least one emoji?
9. Does the SHA256 hash of the password end with the character `a`?

400 Bad Request
`application/json`:

```rs
{
	"result": "naughty",
	"reason": String
}
```

The password is "naughty" because it fails any of the following tests in order:

1. Is the password 8 or more characters?
2. Does the password contain upper and lower case letters, and digits?
3. Are there at least 5 digits in the password?
4. Is the sum of the discrete integers in the string 2023?

The reason returned for the rules violated are, in order, as follows:

1. `"8 chars"`
2. `"more types of chars"`
3. `"55555"`
4. `"math is hard"`

406 Not Acceptable
`application/json`:

```rs
{
	"result": "naughty",
	"reason": "not joyful enough"
}
```

The password is "naughty" because it fails the following test:

- Does the password contain j, o, and y in that order and with each letter occuring no more than once?

451 Unavailable For Legal Reasons
`application/json`:

```rs
{
	"result": "naughty",
	"reason": "illegal: no sandwich"
}
```

The password is "naughty" because it fails the following test:

- Does the password have a 3-length palindrome?

416 Range Not Satisfiable
`application/json`:

```rs
{
	"result": "naughty",
	"reason": "outranged"
}
```

The password is "naughty" because it fails the following test:

- Does the password contain a unicode character from the following blocks?:
  - Miscellaneous Mathematical Symbols B
  - Supplemental Mathematical Operators
  - Miscellaneous Symbols and Arrows

426 Upgrade Required
`application/json`:

```rs
{
	"result": "naughty",
	"reason": "😳"
}
```

The password is "naughty" because it fails the following test:

- Does the password contain at least one emoji?

418 I'm a teapot
`application/json`:

```rs
{
	"result": "naughty",
	"reason": "not a coffee brewer"
}
```

The password is "naughty" because it fails the following test:

- Does the SHA256 hash of the password end with the character `a`?
