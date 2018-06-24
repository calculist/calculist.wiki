Names and Values
================

Every item has a name and a value. For many items, the name and the value will be the same. For example, an item with the text
```
this is an item
```
has the name `this is an item`, and the value `this is an item`. However, an item with the text
```
the magic number [=] 1 + 1 + 1
```
has the name `the magic number`, and the value `3`.

Three Ways to Specify Values
============================

There are three special symbols that you can use to specify values:

- `[:]` for plain text and numbers
- `[=]` for computed values
- `[=>]` for functions

When using `[:]`, values are not computed. For example, the value of the item
```
plain value [:] 1 + 1
```
is not `2`, but simply the text `1 + 1`. However, the value of the item
```
computed value [=] 1 + 1
```
is `2` because values specified with `[=]` are computed.

To create reusable expressions, you can create functions by using `[=>]`. For example,
```
my function [=>] a, b | sqrt(a * a + b * b)
```
is a function that accepts two arguments, `a` and `b`, and returns the square root of the sum of the squares of `a` and `b`. You can then use this function in computable expressions specified with `[=]`. For example,
```
hypotenuse [=] my_function(3, 4)
```
is equivalent to
```
hypotenuse [=] sqrt(3 * 3 + 4 * 4)
```

Computable Expressions
======================

The expression language in Calculist is a simplified form of JavaScript. Calculist supports JavaScript [arithmetic operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Arithmetic_Operators), [comparison operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Comparison_Operators), [logical operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_Operators), and some others. The language is a work in progress. This section of the wiki will become more fleshed out over time.

Variables and Scoping
=====================

Within a computable expression, you can refer to other values by name as variables. For example,
```
my square [=] 2 * 2
my root [=] sqrt(my_square)
```
Notice that the variable name `my_square` contains an underscore `_` where there is a space in the actual item name `my square`. This is because spaces indicate separation in the expression language.

Not all values are available everywhere. For example,
```
first item [:] 1
  nested item [:] 2
last item [=] first_item + nested_item
```
the expression `first_item + nested_item` will result in an error because the variable `nested_item` is indented under `first_item` and therefore outside the scope of `last_item`. As a general rule, a variable is within the scope of an item only if it is declared upwards in the hierarchy of items.

Accessors
=========

There are multiple ways to access items that are not in scope. Two of which are

- dot notation (e.g. `a.b`)
- square bracket notation (e.g. `a["b"]`)

Dot notation allows you to access individual items that are not in scope, via items that are in scope. For example
```
parts
  hubs [:] 39
  spokes [:] 14
  rims [:] 50
  tires [:] 20
  handlebars [:] 48
  frame [:] 380
  fork [:] 40
  seat [:] 33
wheels [=] parts.hubs + parts.rims + parts.spokes + parts.tires
```

Square bracket notation allows you select an array of items that have the same name. If you think of the items as a spreadsheet, the square bracket notation allows you to select a column in the spreadsheet. For example
```
data
  2016-10-10
    temperature [:] 54
    humidity [:] 0.85
  2016-10-11
    temperature [:] 49
    humidity [:] 0.8
  2016-10-12
    temperature [:] 52
    humidity [:] 0.76
median temp [=] median(data["temperature"])
median humidity [=] median(data["humidity"])
```


Built in Variables
==================

There are several built in variables that can be used in computable expressions. As a general convention, variables that start with the dollar sign `$` are properties of the current item.

- `$guid` is the globally unique identifier of the current item.
- `$name` is the name of the current item.
- `$index` is the numerical order of the current item in the current array of items, starting at `0`.
- `$items` is the array of sub-items directly under the current item.
- `$parent` is the parent item of the current item.
- `$value` is the value of the current item. Note that this variable is only available in the context of a command.

There are also global variables that remain constant. The properties and functions of the JavaScript `Math` object are all globally available. See [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math) for more details. Listed below are the available constant variables. As a general convention, constant variables are declared in ALL CAPS.

- `E` is Euler's constant and the base of natural logarithms, approximately 2.718.
- `LN2` is the natural logarithm of 2, approximately 0.693.
- `LN10` is the natural logarithm of 10, approximately 2.303.
- `LOG2E` is the base 2 logarithm of E, approximately 1.443.
- `LOG10E` is the base 10 logarithm of E, approximately 0.434.
- `PI` is the ratio of the circumference of a circle to its diameter, approximately 3.14159.
- `SQRT1_2` is the square root of 1/2; equivalently, 1 over the square root of 2, approximately 0.707.
- `SQRT2` is the square root of 2, approximately 1.414.

Built in Functions
==================

- Functions that return items
  - `@item(guid)` returns the item with the guid `guid`
  - `$item(name/index/function)` returns the first matching item that is downward in the hierarchy of the current item
  - `^item(name/index/function)` returns the first matching item that is upward in the hierarchy, above the current item
  - `*item(name/index/function)` does a full scan of the entire list, breadth first, starting at the top, and returns the first matching item
  - `itemOf(item, name/index/function)` returns the first matching item that is downward in the hierarchy of the provided item
- Functions that return arrays
  - `itemsOf(item)` returns the items of the provided item
  - `filter(array, function)` returns a subset of items/values in `array` for which `function` returns a truthy value
  - `map(array, function)` returns an array of the return values of `function`
  - `reduce(array, function, value)` returns the final return value of `function`
  - `uniq(array)` returns an array of the unique values in `array`
  - `reverse(array)` returns a reversed version of `array`
  - `flatten(array)` returns a flattened array of each item in `array` and its descendants
  - `ungroup(array, n)` returns a concatenated array of the descendant items of each item in `array` at depth `n` (defaults to `1`)
  - `difference(array0, array1)` returns an array of the values of `array0` that are not found in `array1`
  - `intersection(array0, array1)` returns an array of the common values of `array0` and `array1`
  - `union(array0, array1, array2...)` returns an array of the unique values found in either `array0`, `array1`, or both arrays
  - `xor(array0, array1)` returns an array of the unique values found in either `array0`, `array1`, but not both
  - `zip(array0, array1)` returns an ordered array of pairs of items from `array0` and `array1`
  - `unzip(array)` returns the opposite of `zip` as an array of two arrays
- Functions that return values in arrays
  - `find(array, function)` finds the first item in `array` for which `function` returns a truthy value
  - `findLast(array, function)` finds the last item in `array` for which `function` returns a truthy value
- Functions that return numbers
  - `count(array)` returns the number of values/items in `array`
  - `rcount(array)` returns the recursive count of all items and sub-items in `array`
  - `wordCount(item/array/string)` returns the number of words found in the input (recursive)
  - `sum(array)` returns the sum of the values in `array`
  - see [Math Functions](https://github.com/calculist/calculist/wiki/Math-Functions) for more
- Functions that return strings
  - `join(array, string)` concatenates items in `array` as a string, using `string` as the separator
  - `name(item)` returns the name of `item` as a string
  - `toString(item)` returns `item` as a string
- Functions that return booleans
  - `isArray(object)`
  - `isNumber(object)`
  - `isInteger(object)`
  - `isString(object)`
  - `isFunction(object)`
- Functions that return functions
  - `lambda(string, args...)` parses `string` and returns the function defined by `string`, with partially applied `args` (optional)
  - `item(name/index/regexp/function)` returns a function that returns an item that is downward in the hierarchy of the given item
  - logic
    - `and(functions...)` returns a function that returns true if _all_ of the functions in `functions` return truthy when invoked
    - `or(functions...)` returns a function that returns true if _any_ of the functions in `functions` return truthy when invoked
    - `not(function)` returns a function that returns the opposite boolean value of the return value of `function` when invoked
    - `eq(value)` returns a function that returns true if the given argument is equal to `value`
    - `gt(value)` returns a function that returns true if the given argument is greater than `value`
    - `gte(value)` returns a function that returns true if the given argument is greater than or equal to `value`
    - `lt(value)` returns a function that returns true if the given argument is less than `value`
    - `lte(value)` returns a function that returns true if the given argument is less than or equal to `value`
  - function composition
    - `compose(functions...)` returns a function that connects the given functions from right to left
    - `flow(functions...)` same as `compose`, except the functions are connected from left to right
