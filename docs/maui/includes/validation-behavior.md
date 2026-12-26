---
ms.topic: include
---

### ValidationBehavior Properties

The following properties are implemented in the base class, `public abstract class ValidationBehavior`:

|Property  |Type  |Description  |
|---------|---------|---------|
| `Flags` | `ValidationFlags` | Provides an enumerated value that specifies how to handle validation. Once the behavior has validated a value, a change of a validation rule, of `ValidStyle`, of `InvalidStyle` or of `Flags` validates the current `Value` again, whatever the flags, so that `IsValid` follows the current rules. `ForceMakeValidWhenFocused` still keeps a focused view valid. |
| `ForceValidateCommand` | `ICommand` | A command that the behavior supplies and that forces validation. Bind it to a property of your view model (the binding mode is `OneWayToSource`) and execute it with a `CancellationToken`: `ForceValidateCommand.Execute(CancellationToken.None)`. Without one it does nothing. |
| `InvalidStyle` | `Style` | The `Style` to apply to the element when validation fails. Set `ValidStyle` too: without it, the element keeps the `InvalidStyle` after its value becomes valid. |
| `IsNotValid` | `bool` | Indicates whether or not the current value is considered not valid. The default is `false` until the first validation. The binding mode is `OneWayToSource`. |
| `IsRunning` | `bool` | Indicates whether or not the validation is in progress now (waiting for an asynchronous call is finished). The default is `false`. The binding mode is `OneWayToSource`. |
| `IsValid` | `bool` | Indicates whether or not the current value is considered valid. The default is `true` until the first validation, also for an empty `Entry`, so a button that is bound to it starts enabled. To validate from the start, add `ValidateOnAttaching` to `Flags`: an element whose value isn't valid then also starts with its `InvalidStyle`. The binding mode is `OneWayToSource`. |
| `ValidStyle` | `Style` | The `Style` to apply to the element when validation is successful. |
| `Value` | `object` | The value to validate. |
| `ValuePropertyName` | `string` | Allows the user to override the property that will be used as the value to validate. It must name a `BindableProperty`. For any other property, set it to `{x:Null}` first, then bind `Value` yourself. See [Trimming and Native AOT](../trimming-and-native-aot.md#validate-a-property-that-is-not-a-bindableproperty). |

The behavior also puts the element in the `Valid` or `Invalid` visual state, which you can style with `VisualStateManager`.

### ValidationFlags

`Flags` says when the behavior validates. You can combine values, for example `Flags="ValidateOnAttaching,ValidateOnValueChanged"` in XAML. The default is `ValidateOnUnfocused` and `ForceMakeValidWhenFocused`, so an `Entry` is validated when it loses the focus.

|Value  |Description  |
|---------|---------|
| `None` | The behavior doesn't validate by itself. Use `ForceValidate`. |
| `ValidateOnAttaching` | Validates when the behavior is added to the element. |
| `ValidateOnFocused` | Validates when the element gets the focus. |
| `ValidateOnUnfocused` | Validates when the element loses the focus. |
| `ValidateOnValueChanged` | Validates when `Value` changes. |
| `ForceMakeValidWhenFocused` | While the element has the focus, it counts as valid and the value isn't checked. |

### ValidationBehavior Methods

|Method  |Description  |
|---------|---------|
| `ForceValidate(CancellationToken)` | Validates the current `Value` now, whatever the `Flags`. `ForceMakeValidWhenFocused` still keeps a focused element valid. |
