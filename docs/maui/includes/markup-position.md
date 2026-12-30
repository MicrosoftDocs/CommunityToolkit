---
ms.topic: include
---

| In C# Markup | Places the control |
| ------------ | ------------------ |
| `Start()`, `CenterHorizontal()`, `End()`, `FillHorizontal()` | Horizontally |
| `Top()`, `CenterVertical()`, `Bottom()`, `FillVertical()` | Vertically |
| `Center()`, `Fill()` | In both directions |

A control with a width or a height doesn't fill its space: it sits in the middle of it, unless you position it.

In a `VerticalStackLayout` only the horizontal methods have an effect, and in a `HorizontalStackLayout` only the vertical ones.
