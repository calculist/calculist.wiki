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

