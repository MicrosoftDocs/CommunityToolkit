---
ms.topic: include
---

## Supported operations

The following operations are supported:

- `"+"`
- `"-"`
- `"*"`
- `"/"`
- `"%"`
- `"?"` `":"`
- `"=="`
- `"!="`
- `"!"` or `"not"` (write `not` as `not(value)`)
- `"or"` or `"||"`
- `"and"` or `"&&"` if you want to use this in XAML you will need to escape the characters (e.g. `"&amp;&amp;"`)
- `"ge"` or `">="` if you want to use this in XAML you will need to escape the characters (e.g. `"&gt;="`)
- `"gt"` or `">"` if you want to use this in XAML you will need to escape the characters (e.g. `"&gt;"`)
- `"le"` or `"<="` if you want to use this in XAML you will need to escape the characters (e.g. `"&lt;="`)
- `"lt"` or `"<"` if you want to use this in XAML you will need to escape the characters (e.g. `"&lt;"`)
- `"abs"`
- `"acos"`
- `"asin"`
- `"atan"`
- `"atan2(a, b)"` (the angle whose tangent is `a / b`)
- `"ceiling"`
- `"cos"`
- `"cosh"`
- `"exp"`
- `"floor"`
- `"ieeeremainder(a, b)"`
- `"log(value, base)"`
- `"log10"`
- `"max(a, b)"`
- `"min(a, b)"`
- `"pow(a, b)"`
- `"round(value, digits)"`
- `"sign"`
- `"sin"`
- `"sinh"`
- `"sqrt"`
- `"tan"`
- `"tanh"`
- `"truncate"`
- `"^"`
- `"pi"`
- `"e"`
- `"true"`
- `"false"`
- `"null"`
- `"if(condition, a, b)"`, the same as `condition ? a : b`
- `"int"` (rounds to the nearest whole number)
- `"double"`
- `"bool"`
- `"str"`
- `"len"` (the number of characters)

Examples, with `x` as the value of the binding (in a `MultiBinding`, `x` is the same as `x0`, the first value):

| Expression | Value of `x` | Result |
|---------|---------|---------|
| `min(x, 100)` | 150 | 100 |
| `round(x / 3, 2)` | 10 | 3.33 |
| `if(x >= 5, "Pass", "Fail")` | 7 | `pass` |

The converter currently changes the whole expression to lower case, including text in quotes ([CommunityToolkit/Maui#3619](https://github.com/CommunityToolkit/Maui/issues/3619)).

A number in the expression is a `double`, and `==` and `!=` currently don't convert types ([CommunityToolkit/Maui#3618](https://github.com/CommunityToolkit/Maui/issues/3618)). With an `int` value, `x == 5` is always `false`. Write `double(x) == 5` instead.

In XAML, write `&quot;` for each double quote: `ConverterParameter='if(x &gt;= 5, &quot;Pass&quot;, &quot;Fail&quot;)'`.
