# json-sl Value Parser
json-sl will parse properties. The Value Parser does not parse arrays (or their values), numbers, booleans, or null. The value parser also is not responsible for property names. The only thing the Value Parser will parse is strings that are assigned to properties.

## Inside the String
json-sl will summon the Value Parser to parse every string-type property. The contents in the string must conform to the Value Parser's syntax rules, or else the Value Parser will generate syntax errors.

### Regular JSON Strings?
`.` may be used as the first character in a string to act as a comment. This essentially allows you to use regular JSON strings by prefixing the string with `.`

`json-sl`:
```JSON
{
  "name": ".Spencer"
}
```
`JSON`:
```JSON
{
  "name": "Spencer"
}
```

## Maths
json-sl is mostly concerned with numbers. The Value Parser supports mathematical operators. 
```JSON
{
  "a": 4,
  "b": 3,
  "value": "(a + b)! * 32"
}
```
Which results in:
```JSON
161280
```
Here are the mathematical operators:
* **+** `e + e` Addition
* **-** `e - e` Subtraction
* **\*** `e * e` Multiplication
* **/** `e / e` Division
* **^** `e ^ e` Exponent
* **!** `e!` Factorial
* **%** `e%` Percent _(n/100)_
* **()** `(e)` Parenthesis

The Value Parser also supports the constants `E` and `PI` (it's referencing JavaScript's `Math.E` and `Math.PI` values)

## Built-in Functions
The Value Parser supports built-in functions.

### `rand ( e:min , e:max )`
Generates a random number between `min` and `max`.
```JSON
{
  "roll": "rand(1, 7)"
}
```

### `round ( e )`
Rounds a number to the closest whole number.
```JSON
{
  "value": "round(3.14)"
}
```
Result:
```JSON
3
```

### `range ( e:end )`
Generates a range of numbers starting at `0` until `end` (inclusive)
```JSON
{
  "value": "range(3)"
}
```
Result:
```JSON
[0, 1, 2, 3]
```

### `range ( e:start, e:end )`
Generates a range of numbers starting at `start` until `end` (inclusive)
```JSON
{
  "value": "range(3, 10)"
}
```
Result:
```JSON
[3, 4, 5, 6, 7, 8, 9, 10]
```

### `range ( e:start, e:end, e:step )`
Generates a range of numbers starting at `start` until `end` (inclusive), counting by `step`. The `end` will not be included if it doesn't fall in line with `step`.
```JSON
{
  "value": "range(3, 10, 2)"
}
```
Result:
```JSON
[3, 5, 7, 9]
```