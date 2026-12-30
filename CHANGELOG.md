# Change Logs

## v0.0.4

 - fix `code length overflow` at certain text lengths ( e.g. alphanumeric 192-217, CJK 64-72 ) by retrying with larger type number
 - options passed to `make` / `svg` now override options given in constructor
 - honor `correctLevel` option ( in addition to `level` )


## v0.0.3

 - upgrade dependencies


## v0.0.2

 - remove unnecessary margin
