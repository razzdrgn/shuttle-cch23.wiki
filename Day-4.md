# Endpoints
## /4/strength
Implemented Dec 04, 2023
### POST application/json
#### Input
```json
[{ "name": String, "strength": isize }, ...]
```
#### Output
200 OK
`text/plain`: Sum of all "strength" values
## /4/contest
Implemented Dec 04, 2023
### POST application/json
#### Input
```javascript
[{
	"name": "{String}",
	"strength": 0_isize,
	"speed": f32,
	"height": isize,
	"antler_width": isize,
	"snow_magic_power": isize,
	"favorite_food": String,
	"cAnD13s_3ATeN-yesT3rdAy": isize
}, ...]
```
#### Output
200 OK
`application/json`: 
```json
{
	"fastest": "Speeding past the finish line with a strength of {isize} is {String}",
	"tallest": String,
	"magician": String,
	"consumer": String
}
```