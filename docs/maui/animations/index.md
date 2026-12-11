---
title: Animations - .NET MAUI Community Toolkit
author: bijington
description: The .NET MAUI Community Toolkit provides a collection of pre-built, reusable animations to make developers lives easier.
ms.date: 12/11/2026
---

# Animations

The .NET Multi-platform App UI (.NET MAUI) animation classes target different properties of visual elements, with a typical basic animation progressively changing a property from one value to another over a period of time.

For further information on Animations please refer to the [.NET MAUI documentation](/dotnet/maui/user-interface/animation/basic).

## .NET MAUI Community Toolkit Animations

The .NET MAUI Community Toolkit provides a collection of pre-built, reusable animations that can be used in both C# and XAML. Here are the animations provided by the toolkit:

| Animation | Description |
| --------- | ----------- |
| [`BounceAnimation`](../animations/bounce-animation.md) | The `BounceAnimation` hops the view up and down, with two smaller hops after the first. |
| [`FadeAnimation`](../animations/fade-animation.md) | The `FadeAnimation` animates the opacity of the view to a specified opacity and then back to the original. |
| [`FlipHorizontalAnimation`](../animations/flip-horizontal-animation.md) | The `FlipHorizontalAnimation` flips the view around its y-axis and then back. |
| [`FlipVerticalAnimation`](../animations/flip-vertical-animation.md) | The `FlipVerticalAnimation` flips the view around its x-axis and then back. |
| [`HeartbeatAnimation`](../animations/heartbeat-animation.md) | The `HeartbeatAnimation` beats the view twice like a heart, growing and shrinking it each time. |
| [`RotateAnimation`](../animations/rotate-animation.md) | The `RotateAnimation` turns the view by a specified angle, a full turn by default, and returns it to its original rotation. |
| [`RubberBandAnimation`](../animations/rubber-band-animation.md) | The `RubberBandAnimation` stretches the view wide and flat, then tall and thin, and wobbles it back to rest. |
| [`ScaleAnimation`](../animations/scale-animation.md) | The `ScaleAnimation` scales the view to a specified scale and then back to the original. |
| [`ShakeAnimation`](../animations/shake-animation.md) | The `ShakeAnimation` shakes the view sideways, with each swing smaller than the last. |
| [`SwingAnimation`](../animations/swing-animation.md) | The `SwingAnimation` swings the view like a sign hanging from its top edge. |
| [`TadaAnimation`](../animations/tada-animation.md) | The `TadaAnimation` shrinks the view with a tilt, grows it while it wiggles and then settles it. |
| [`WobbleAnimation`](../animations/wobble-animation.md) | The `WobbleAnimation` sways the view from side to side with a matching tilt, each sway smaller. |

## Behavior shared by the toolkit's animations

- **Cancelling:** cancelling the token mid-run returns the view to its original values, then the awaited `Animate` throws `OperationCanceledException`. A token that is already cancelled throws before the view changes. Through `AnimationBehavior`, the command ends without an exception.
- **Stopping Fade, Scale, Rotate, FlipHorizontal and FlipVertical:** `FadeAnimation`, `ScaleAnimation`, `RotateAnimation`, `FlipHorizontalAnimation` and `FlipVerticalAnimation` return the view to its original values when they are stopped, for example by `CancelAnimations()`. The view returns right after the code that stopped them returns (on the next turn of the UI thread), so the code that stopped them still reads the value the animation reached. Then the `Task` completes. The view does not return when another animation of that property starts, or when you set the property yourself, even to exactly the value the animation had reached. That other animation can be the same animation started again or your own `...ToAsync` of that property. For the scale, it can also be `HeartbeatAnimation` or `TadaAnimation`. For the rotation, it can also be `SwingAnimation`, `TadaAnimation` or `WobbleAnimation`. .NET MAUI's own animations stay where they were stopped.
- **Stopping Bounce, Heartbeat, RubberBand, Shake, Swing, Tada and Wobble:** `BounceAnimation`, `HeartbeatAnimation`, `RubberBandAnimation`, `ShakeAnimation`, `SwingAnimation`, `TadaAnimation` and `WobbleAnimation` return the view to its original values at once when their token is cancelled, an `AnimationBehavior` of the view is triggered, or one of these seven starts on the view. `CancelAnimations()` does not stop them: cancel the token or trigger an `AnimationBehavior` instead.
- **A handler or `Easing` that throws:** an exception thrown by a `PropertyChanged` handler while the animation sets the property, including when it sets it back, stops the animation and faults the returned `Task`. .NET MAUI leaves that property unable to change, so it keeps the value of the write whose handler threw, and the other properties end as usual. An exception thrown by the `Easing` does the same, and the view returns to its original values. An `OperationCanceledException` ends the `Task` as canceled. Through `AnimationBehavior`, [`SetShouldSuppressExceptionsInAnimations(true)`](../options.md#setshouldsuppressexceptionsinanimations) catches such an exception. In .NET MAUI's own animations, such an exception is not caught and, by default, crashes the app.
- **Bindings, Styles and other changes:** after a run in which nothing else set the property, a OneWay binding, a Style or an earlier value applies again. If your code, a binding's source, a Style or a VisualState sets or clears the property while the animation runs, or while a toolkit animation it replaced was running, the property ends at that value: a binding that set it keeps following its source, and a value you set stays. Either way, a TwoWay binding's source gets the value the view ends at. The animation shows even while a VisualState or Trigger setter of the property is active. Some rare setups end differently: see [Rare setups](#rare-setups).
- **Token cancelled late:** an animation's `Task` ends as canceled when its token is cancelled before the `Task` ends, even when something else already stopped the animation or it already reached its end.
- **Values that aren't finite:** the animations never write `NaN` or infinity. A frame that would write one is skipped: for example a frame for which the `Easing` returns `NaN`, or the first frame of a 0 ms animation on Android.
- **Any thread:** `Animate` can be called from any thread. The animations run on the view's dispatcher, and each run reads its settings, such as `Length` and `Easing`, once there, when it starts. A setting you change during a run applies to the next run. Off the UI thread, `ShakeAnimation` reports a `ReducingAmount` of 0 or less by faulting the returned `Task` instead of throwing.
- **System animations off:** with the system's animations off (for example Reduce Motion on iOS and Mac Catalyst, "Remove animations" on Android, or "Animation effects" off on Windows), `Animate` completes at once and leaves the view at its original values, also when they are switched off while an animation runs.

### Bounce, Heartbeat, RubberBand, Shake, Swing, Tada and Wobble

`BounceAnimation`, `HeartbeatAnimation`, `RubberBandAnimation`, `ShakeAnimation`, `SwingAnimation`, `TadaAnimation` and `WobbleAnimation` each play a fixed series of movements, such as hops, beats or swings.

- They work relative to the view's original values and return every value they change when they end, except a value that your own `...ToAsync` reaches after it stops them (see below), or a value that something else set while they ran.
- A view runs only one of them at a time. Starting any of them, including the same one again, stops the one that is running and returns the view to its original values first.
- Starting `ScaleAnimation` stops a running `HeartbeatAnimation` or `TadaAnimation`, and starting `RotateAnimation` stops a running `SwingAnimation`, `TadaAnimation` or `WobbleAnimation`. The stopped animation returns the view to its original values first. Any of the seven that animates only other properties keeps running.
- Calling `Animate` on one of them stops a running `RotateToAsync`, `ScaleToAsync`, `ScaleXToAsync` or `ScaleYToAsync` of the properties it animates, including a running `RotateAnimation` or `ScaleAnimation`. When it stops a `RotateAnimation` or `ScaleAnimation`, or starts right after one was stopped (as an `AnimationBehavior` trigger does), it works relative to, and returns to, the value the view had before that animation started; when it stops your own `...ToAsync`, it works from where that animation left the view.
- `BounceAnimation`, `ShakeAnimation` and `WobbleAnimation` do not stop a running `TranslateToAsync`, because `TranslateToAsync` moves both axes as one animation, and stopping it would also stop the other axis partway. They add their offset on top of it instead, so it still reaches its target and the view stays there when they end. The same holds for a `TranslateToAsync` that starts while one of them runs. `AnimationBehavior` does stop it, because the behavior stops the view's running `...ToAsync` animations before it starts one (see [AnimationBehavior](../behaviors/animation-behavior.md)).
- A `TranslateToAsync` that begins partway through `BounceAnimation`, `ShakeAnimation` or `WobbleAnimation` starts from the view's current translation, which already includes that animation's offset, so the offset shows twice at first. The extra offset shrinks as the translation moves and is gone when it reaches its target, where the view ends. Likewise, a translation you read while one of them runs includes its offset, so a target built from it keeps that offset in the view's final position. To avoid both, start the `TranslateToAsync`, and read any translation its target uses, before that animation starts or after it ends.
- Your own `ScaleToAsync`, `ScaleXToAsync`, `ScaleYToAsync` or `RotateToAsync` that starts while one of them animates the same property stops it, as `ScaleAnimation` and `RotateAnimation` do. The stopped animation ends in its next frame, its awaited `Animate` completes, its other properties return to their original values, and the view keeps the value your animation reaches. Setting the property yourself does not stop them.
- `Easing` applies to the progress of the whole animation, not to each movement, so use one that stays within 0 to 1 and only increases, such as `Linear`, `SinInOut` or `CubicOut`. `SpringOut` plays every movement early, then holds the view still until `Length` ends. `BounceOut` runs through the movements in about the first third of `Length`, then moves the view back and forth within the last one. `SpringIn` holds the view still until late in the run. `ShakeAnimation` is the exception: its `Easing` shapes each movement.

### Rare setups

In these rare setups, the view or a binding's source can end differently from the rules above, and in one Android setup the app can hang. If a property must end at its original value, set it after the animation ends.

- **A `PropertyChanged` handler that sets the animated property**, for example to clamp or round each frame's value: the run can end at the handler's last value. While a VisualState or Trigger setter of that property is active, the view ends at the setter's value, but the last `PropertyChanged` event and a TwoWay source keep the last frame the handler reacted to, until the property changes again.
- **A TwoWay source that changes the value it is given**, such as an `int` view model or a converter that rounds: the run ends at the original value as the source changes it, for example rounded. A source that changes only some values, such as one that clamps, can end the run at the last value it changed.
- **A TwoWay source that raises `PropertyChanged` for only some changes**, such as above a threshold: the run can end at a frame the source reported. Raise it for every change while an animation runs.
- **A TwoWay source that raises `PropertyChanged` again without a change, or after the change** (off the UI thread, or through `Dispatcher.Dispatch`): the run ends at the value the view showed when the source raised it, so starting one of `BounceAnimation`, `HeartbeatAnimation`, `RubberBandAnimation`, `ShakeAnimation`, `SwingAnimation`, `TadaAnimation` and `WobbleAnimation` while one of them runs can move the view further each time. Raise `PropertyChanged` once per change, in the setter, on the UI thread.
- **A TwoWay source that raises no `PropertyChanged`, or a OneWayToSource binding:** when a `ClearValue`, or leaving a VisualState, changes the view near the end of the run, after its last change, the source keeps the value it had before, as it does without the animation.
- **A binding set or replaced during a run**, directly or through a VisualState or Trigger setter: the frame the view showed then stays under the binding, and a later Style or `ClearValue` can show it again. On .NET MAUI 11.0.10, a Style setter that is a binding does the same. From .NET MAUI 11.0.20 on, such a Style setter ends the run at its value, like any other Style. So does a VisualState setter that is a binding, when an implicit Style brings it for the Normal state or a state of your own (not one that .NET MAUI enters itself, such as Disabled or PointerOver). Inside a frame's `PropertyChanged`, a new TwoWay binding to an `int` view model can overwrite the view model with the original value, and a OneWay binding that replaces a TwoWay binding to an `int` view model there doesn't show. Set bindings before the animation starts or after its `Task` ends.
- **A `DynamicResource` on an animated property:** the animation's writes replace it, as .NET MAUI's own animations do, so later changes of the resource don't show.
- **On Android, a `PropertyChanged` handler that starts the animation again when a stopped run returns the view, followed by a handler that sets the property on every change**, even to the value it already has (for example, to round it): rarely, the app hangs. The loop is in .NET MAUI, which hangs the same way with two plain handlers and no toolkit animation. Set the property only when the handler changes the value, or subscribe that handler before the one that starts the animation.
- **On Windows, a `PlaneProjection` you set on the platform view with the rotations .NET MAUI writes for the view's `RotationX` and `RotationY`, before a flip or after you stop one but before it returns:** if the flip ends with the view at 0 and another transform set, such as `Rotation`, `Scale` or a translation, the flip removes that projection, because it can't tell it from the one .NET MAUI leaves behind. A projection set before the flip is affected only when the flip was stopped before it turned the view and you then set `RotationX` or `RotationY` to 0 before it returned. Without another transform, .NET MAUI removes it the same way. Set the projection, and `RotationX` or `RotationY`, after the flip's `Task` completes.
- **On Windows, the view's first `Clip` or `Shadow` set, or its last one removed, while a flip runs:** .NET MAUI moves the view into a new container, or out of one, without telling the flip. If the flip ends with the view at 0 and another transform set (`Rotation`, `Scale` or a translation), the view keeps the flip's last angle until its `RotationX` or `RotationY` changes again or every transform is back at rest. Set or remove the `Clip` or `Shadow` before the flip starts or after its `Task` completes.

The [animation write contract](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui.UnitTests/Animations/AnimationWriteContract.md) has the full list, with the tests that check each case.

## Creating custom animations

All animations provided by the .NET MAUI Community Toolkit inherit from our `BaseAnimation` class. In order to create any custom animation of your choosing you can do the same. A custom animation does not get the behavior described in [Behavior shared by the toolkit's animations](#behavior-shared-by-the-toolkits-animations).

The following example shows how to change the `BackgroundColor` of a `VisualElement` using our very own [`BackgroundColorTo`](../extensions/color-animation-extensions.md#backgroundcolorto) extension method.

```csharp
using CommunityToolkit.Maui.Animations;
using CommunityToolkit.Maui.Extensions;

partial class PaintTheRainbowAnimation : BaseAnimation
{
    public override async Task Animate(VisualElement view, CancellationToken token = default)
    {
        await view.BackgroundColorTo(Colors.Red, token: token);
        await view.BackgroundColorTo(Colors.Orange, token: token);
        await view.BackgroundColorTo(Colors.Yellow, token: token);
        await view.BackgroundColorTo(Colors.Green, token: token);
        await view.BackgroundColorTo(Colors.Blue, token: token);
        await view.BackgroundColorTo(Colors.Indigo, token: token);
        await view.BackgroundColorTo(Colors.Violet, token: token);
    }
}
```
