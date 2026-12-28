---
title: SegmentedControl - .NET MAUI Community Toolkit
author: StephaneDelcroix
description: "The SegmentedControl shows a horizontal row of mutually exclusive text segments, of which at most one is selected."
ms.date: 12/25/2026
---

# SegmentedControl

The `SegmentedControl` shows a horizontal row of mutually exclusive text segments, of which at most one is selected. It's a compact way to switch between a few views or modes, such as **Day**, **Week** and **Month**.

It uses the native control of each platform:

| Platform | Control |
| --- | --- |
| iOS and Mac Catalyst | `UISegmentedControl` |
| Android | Material segmented buttons: a `MaterialButtonToggleGroup` of outlined `MaterialButton`s |
| Windows | A horizontal group of `RadioButton`s with the toggle button style |

The `SegmentedControl` adds no dependency to your app.

![Screenshot of SegmentedControls on iOS and on Android](../images/views/segmented-control/segmented-control.png "SegmentedControls on iOS (left) and Android (right): segments set in XAML, bound segments, custom colors and a disabled control")

![Screenshot of SegmentedControls on Mac Catalyst](../images/views/segmented-control/segmented-control-mac-catalyst.png "SegmentedControls on Mac Catalyst")

## Basic usage

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the SegmentedControl

The following example shows a `SegmentedControl` with segments declared in XAML.

```xml
<toolkit:SegmentedControl SelectedIndex="0" VerticalOptions="Start">
    <toolkit:SegmentedControl.Segments>
        <x:Array Type="{x:Type x:String}">
            <x:String>Day</x:String>
            <x:String>Week</x:String>
            <x:String>Month</x:String>
        </x:Array>
    </toolkit:SegmentedControl.Segments>
</toolkit:SegmentedControl>
```

The following example binds the segments and the selection to a view model. `SelectedIndex` binds `TwoWay` by default, so the segment the user selects updates `SelectedModeIndex`. The view model has a `string[]` property `Modes` and an `int` property `SelectedModeIndex`. Set `x:DataType` on the page, so that the bindings are compiled and also work in a trimmed app.

```xml
<toolkit:SegmentedControl Segments="{Binding Modes}"
                          SelectedIndex="{Binding SelectedModeIndex}"
                          TextColor="{AppThemeBinding Light=DarkSlateGray, Dark=LightGray}"
                          SelectedTextColor="White"
                          SelectedSegmentColor="MediumPurple"
                          VerticalOptions="Start" />
```

### C#

The following example shows how to add a `SegmentedControl` in C#.

```csharp
using CommunityToolkit.Maui.Views;

var segmentedControl = new SegmentedControl
{
    Segments = ["Day", "Week", "Month"],
    SelectedIndex = 0,
    SelectedSegmentColor = Colors.MediumPurple,
    VerticalOptions = LayoutOptions.Start
};

segmentedControl.SelectionChanged += (sender, e) =>
    Console.WriteLine($"Selected segment: {e.SelectedIndex} (was {e.PreviousSelectedIndex})");
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| `Segments` | `IReadOnlyList<string>` | The text of each segment, in display order. When the collection implements `INotifyCollectionChanged`, such as an `ObservableCollection<string>`, the control updates its segments when the collection changes. A `null` value is converted to an empty list. |
| `SelectedIndex` | `int` | The index of the selected segment, or -1 when no segment is selected. This property uses the `TwoWay` binding mode and has a default value of -1. |
| `TextColor` | `Color?` | The color of the text of the segments that aren't selected, or `null` for the platform's default color. |
| `SelectedTextColor` | `Color?` | The color of the text of the selected segment, or `null` for `TextColor` or the platform's default color. |
| `SelectedSegmentColor` | `Color?` | The background color of the selected segment, or `null` for the platform's default color. |

### SelectedIndex

- A value below -1, or a value that isn't an index of `Segments` once it has segments, is converted to -1.
- A value set while `Segments` is empty, as XAML or a binding may do before the segments arrive, selects its segment once that segment is added.
- When segments are inserted, removed, moved or replaced, `SelectedIndex` follows the selected segment. It becomes -1 when the selected segment is removed.
- When the user selects a segment, or when the control changes `SelectedIndex` to follow its segment, a `OneWay` binding or a `Style` that sets `SelectedIndex` still applies its later values.

Like the native controls, the `SegmentedControl` keeps a segment selected when the user taps it again. Set `SelectedIndex` to -1 to clear the selection.

`IsEnabled` applies to every segment, including segments that are added while the control is disabled.

## Events

The `SegmentedControl` defines a `SelectionChanged` event, which is raised when `SelectedIndex` changes, whether the user selected a segment or your app changed it. It's also raised when the selected segment is removed.

When a change of `Segments` moves or clears the selection, `SelectionChanged` is raised while the collection raises its `CollectionChanged` event. An `ObservableCollection<T>` with several subscribers doesn't allow changes at that moment, so a handler that changes the same collection should dispatch that change, for example with `Dispatcher.Dispatch`. .NET MAUI also applies a value that a handler sets to `SelectedIndex` only after the handler returns, so a handler that sets `SelectedIndex` and then changes `Segments` should dispatch the change of the segments too.

### SegmentedControlSelectionChangedEventArgs

Event argument which contains the previous and the new selected index.

#### Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| `PreviousSelectedIndex` | `int` | The index of the segment that was selected before, or -1 when no segment was selected. |
| `SelectedIndex` | `int` | The index of the selected segment, or -1 when no segment is selected. |

## Accessibility

Each platform's screen reader announces the segments with the semantics of its native control: VoiceOver reads the segments of the `UISegmentedControl`, TalkBack reads the Material toggle buttons and their checked state, and Narrator reads each segment as a radio button with its selected state and its position in the group.

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/SegmentedControl/).

## API

You can find the source code for `SegmentedControl` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Views/SegmentedControl).
