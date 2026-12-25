---
ms.topic: include
---

| In C# Markup | Sets |
| ------------ | ---- |
| `Width(120)`, `Height(44)`, `Size(120, 44)`, `Size(48)` | The requested width and height. `Size(48)` sets both. |
| `MinWidth(120)`, `MinHeight(44)`, `MinSize(120, 44)` | The smallest width and height |
| `MaxWidth(480)`, `MaxHeight(320)`, `MaxSize(480, 320)` | The largest width and height |
| `Margin(16, 8)`, `Margin(0, 8, 0, 0)`, `Margins(left: 16)` | The space around the control |
| `Padding(24, 12)`, `Paddings(left: 24)` | The space between the edge of the control and its content |

With two values, `Margin` and `Padding` take the horizontal value first, then the vertical value. With four, they take left, top, right and bottom. `Margins` and `Paddings` set every side you leave out to 0.
