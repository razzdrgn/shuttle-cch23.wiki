# Endpoints

## /13/sql

Implemented Dec 13, 2023

### GET

200 OK
`text/plain`:
Result of `SELECT 20231213 number`: 20231213

## /13/reset

Implemented Dec 13, 2023

### POST

200 OK

Database will drop table and reinitialize to default schema

## /13/orders

Implemented Dec 13, 2023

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

## /13/orders/total

Implemented Dec 13, 2023

### GET

200 OK
`application/json`:

```rs
{ "total": i32 }
```

Sum total of all 'quantity' fields

## /13/orders/popular

Implemented Dec 13, 2023

### GET

200 OK
`application/json`:

```rs
{ "popular": String }
```

The 'gift_name' with the highest sum of 'quantity' fields
