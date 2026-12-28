---
ms.topic: include
---

### TextDecorationFlags

`DecorationFlags` says how the text is changed before it is validated. The text in the control stays the same. You can combine values. The default is `None`.

|Value  |Description  |
|---------|---------|
| `None` | The text is validated as it is. |
| `TrimStart` | Removes white space at the start. |
| `TrimEnd` | Removes white space at the end. |
| `Trim` | `TrimStart` and `TrimEnd`. |
| `NullToEmpty` | Validates `null` as an empty string. |
| `NormalizeWhiteSpace` | Replaces several white space characters in a row with the first of them. |
