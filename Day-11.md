# Endpoints

## /11/assets/{asset}

Implemented Dec 11, 2023

### GET

200 OK
`image/png`:
Images stored in the Asset folder.

## /11/red_pixels

Implemented Dec 11, 2023

### POST

#### Input

`multipart/form-data`:

| Form Item | Form Data   |
| --------- | ----------- |
| image     | `image/png` |

An image with which to process, to be converted to RGB8 encoding.

#### Output

200 OK
`text/plain`:
Number of pixels where red value is greater than the sum of blue and green values.
