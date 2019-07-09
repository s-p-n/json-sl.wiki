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

## Operators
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
Here are the operators supported:
* **+** `a + b` Addition
* **-** `a - b` Subtraction
* **\*** `a * b` Multiplication
* **/** `a / b` Division
* **^** `a ^ b` Exponent
* **!** `a!` Factorial
* **%** `a%` Percent (n/100)
* **()** `(a + b) / 3`

