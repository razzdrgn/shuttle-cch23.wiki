# Endpoints

## /14/unsafe

### POST

#### Input

`application/json`:

```rs
{ "content": String }
```

JSON object with content containing HTML stored as a string.

#### Output

200 OK
`text/html`:
A simple HTML page whose title is "CCH23 Day 14" and body is the HTML from the input

## /14/safe

### POST

#### Input

`application/json`:

```rs
{ "content": String }
```

JSON object with content containing HTML stored as a string.

#### Output

200 OK
`text/html`:
A simple HTML page whose title is "CCH23 Day 14" and body is the HTML from the input, but with `<`, `>`, and `"` characters replaced with `&lt;`, `&gt;`, and `&quot;` respectively, to prevent XSS attacks
