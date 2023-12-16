# Endpoints

## /7/decode

Implemented Dec 07, 2023

### POST

#### Headers

- Cookie
  - recipe: base64 encoded string

#### Output

200 OK
`text/plain`:
Decoded 'recipe' cookie header

## /7/bake

Implemented Dec 07, 2023

### POST

#### Headers

- Cookie
  - recipe: base64 encoded JSON [input](#Input)

#### Input

```rs
{
	"recipe": { String: usize, ... },
	"pantry": { String: usize, ... }
}
```

JSON Object map containing a 'recipe' map containing named ingredients and quantities, and a corresponding 'pantry' map to compare against.

#### Output

200 OK
`application/json`:

```rs
{
	"cookies": usize,
	"pantry": { String: usize, ... }
}
```

JSON Object map containing a 'cookies' value, with the total number of cookies able to be baked, and the 'pantry' map from the input with the 'recipe' items subtracted based on the number of cookies baked.
