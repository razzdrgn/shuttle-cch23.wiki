# Endpoints

## /12/save/{String}

Implemented Dec 12, 2023

### POST

#### Output

200 OK

## /12/load/{String}

Implemented Dec 12, 2023

### GET

200 OK
`text/plain`:
Integer number of seconds since key was last saved via [/12/save/{String}](#12saveString)

## /12/ulids

Implemented Dec 12, 2023

### POST

#### Input

`application/json`:

```rust
[ String, ...]
```

Array of strings containing ULIDs.

#### Output

200 OK
`application/json`:

```rust
[ String, ... ]
```

Array of strings containing UUIDs converted from the input ULIDs.

## /12/ulids/{u32}

Implemented Dec 12, 2023

### POST

#### Input

`application/json`:

```rust
[ String, ...]
```

Array of strings containing ULIDs.

#### Output

200 OK
`application/json`:

```rs
{
	"christmas eve": usize,
	"weekday": usize,
	"in the future": usize,
	"LSB is 1": usize
}
```

JSON Object map containing the count of ULIDs that were generated:

- On Christmas Eve
- On a weekday matching the {u32} of the path requested (Monday as 0 index)
- On a date beyond the server's date/time
- With a least significant bit of 1
