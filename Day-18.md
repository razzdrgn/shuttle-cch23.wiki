# Endpoints

## /18/reset

Implemented Dec 18, 2023

### POST

200 OK

Database will drop table and reinitialize to default schema

## /18/orders

Implemented Dec 18, 2023

### POST

#### Input

`application/json`:

```rs
[
	{
		"id": i32,
		"region_id": i32,
		"gift_name": String,
		"quantity": i32
	},
	...
]
```

Array of Gift Objects keyed by 'id'

#### Output

200 OK

## /18/regions

Implemented Dec 18, 2023

### POST

#### Input

`application/json`:

```rs
[
	{
		"id": i32,
		"name": String
	},
	...
]
```

Array of Region Objects keyed by 'id'

#### Output

200 OK

## /18/regions/total

Implemented Dec 18, 2023

### GET

200 OK
`application/json`:

```rs
[
	{ "region": String, "total": i32 },
	...
]
```

Array of map objects containing the region string and the total quantity of gifts with matching region ids.

## /18/regions/top_list/{i32}

Implemented Dec 18, 2023

### GET

200 OK
`application/json`:

```rs
[
	{ "region": String, "top_gifts": [String, ...] },
	...
]
```

Returns an array of region objects with their name keyed, and a "top gifts" array of the top {i32} gifts for the region by total quantity.