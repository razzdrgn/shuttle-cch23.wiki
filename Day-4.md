# Endpoints

## /4/strength

Implemented Dec 04, 2023

### POST

#### Input

`application/json`:

```rs
[{ "name": String, "strength": isize }, ...]
```

Array of 'deer' objects containing names and strengths as Strings and signed ints respectively.

#### Output

200 OK
`text/plain`:
Sum of all "strength" values

## /4/contest

Implemented Dec 04, 2023

### POST application/json

#### Input

`application/json`:

```rs
[
	{
	"name": String,
	"strength": isize,
	"speed": f32,
	"height": isize,
	"antler_width": isize,
	"snow_magic_power": isize,
	"favorite_food": String,
	"cAnD13s_3ATeN-yesT3rdAy": isize
}, ...]
```

Array of 'deer' objects, keyed by name string, with attributes to perform operations on.

#### Output

200 OK
`application/json`:

```rs
{
	"fastest": String,
	"tallest": String,
	"magician": String,
	"consumer": String
}
```

JSON object map containing human-readable output strings describing the input deer objects with the highest speed, height, snow_magic_power, and candies eaten attributes respectively.
