# Endpoints

## /6

Implemented Dec 06, 2023

### POST

#### Input

`text/plain`:
String with which to count elves and shelves.

#### Output

200 OK
`application/json`:

```rs
{
	"elf": usize,
	"elf on a shelf": usize,
	"shelf with no elf on it", usize
}
```

JSON Object map containing the number of elves, elves on shelves, and shelves without elves. Counts overlapping matches.
