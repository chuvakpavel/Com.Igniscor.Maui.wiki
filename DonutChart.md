# Description

`DonutChart` is a simple, highly customizable donut chart.

***

# Examples

Horizontal:

![AndroidDonutChartDemo](https://github.com/chuvakpavel/Com.Igniscor.Maui/blob/main/WikiFiles/DonutChart/DonutChartExperementAndroid.gif)
![IOSDonutChartDemo](https://github.com/chuvakpavel/Com.Igniscor.Maui/blob/main/WikiFiles/DonutChart/DonutChartExperementIOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
 <donutChartControl:DonutChart
    ItemsSource="{Binding Expenses}"
    HolePrimaryText="{Binding HolePrimaryText}"
    HoleSecondaryText="{Binding TotalValue}"
    HoleCommand="{Binding HoleTouchCommand}"
    SectorCommand="{Binding SectorTouchCommand}"
    HoleRadius="{Binding HoleRadius}"
    HolePrimaryTextColor="Blue"
    HoleSecondaryTextColor="Red"
    SeparatorsWidth="{Binding SeparatorsWidth}"
    SeparatorsColor="Black"
    DescriptionCircleRadius="{Binding DescriptionCircleRadius}"
    LineToCircleLength="{Binding LineToCircleLength}"
    OuterRadius="{Binding InnerMargin}"
    HolePrimaryTextScale="{Binding HolePrimaryTextScale}"
    HoleSecondaryTextScale="{Binding HoleSecondaryTextScale}"
    HeightRequest="200" />
```

</p>
</details>

***

# Propertes

## ItemsSource Property

A `ObservableCollection<BaseDonutChartItem>` value representing item source for `DonutChart`.
```c#
var donutChart = new DonutChart
{
   ItemsSource = new ObservableCollection<BaseDonutChartItem>(),
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  ItemsSource="{Binding itemsSource}"
   ... />
```

## SectorCommand Property

A `ICommand?` value representing command that executed when tap on the description circle.

```c#
var donutChart = new DonutChart
{
   SectorCommand = new Command(()=>
    {
      ...
    }),
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  SectorCommand="{Binding sectorCommand}"
   ... />
```

## HoleCommand Property

A `ICommand?` value representing command that executed when tap on the hole inside the circle.
```c#
var donutChart = new DonutChart
{
   HoleCommand = new Command(()=>
    {
      ...
    }),
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HoleCommand="{Binding holeCommand}"
   ... />
```

## EmptyStateColor Property

A `Maui.Graphics.Color` value representing color for `DonutChart` which applies, when _ItemsSource_ empty. Defult value `Colors.Transparent`.

```c#
var donutChart = new DonutChart
{
   HoleCommand = Colors.Red,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HoleCommand="Red"
   ... />
```

## HoleRadius Property

A `float` value representing radius for the hole inside the circle. Default value 0.5f.

```c#
var donutChart = new DonutChart
{
   HoleRadius = 1.0f,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HoleRadius="1.0f"
   ... />
```

## HolePrimaryText Property

A `string` value representing upper text in the hole. Default value `String.Empty`.

```c#
var donutChart = new DonutChart
{
   HolePrimaryText = "Text",
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HolePrimaryText="Text"
   ... />
```

## HoleSecondaryText Property

A `string` value representing lower text in the hole. Default value `String.Empty`.

```c#
var donutChart = new DonutChart
{
   HoleSecondaryText = "Text",
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HoleSecondaryText="Text"
   ... />
```

## HolePrimaryTextScale Property

A `float` value representing scale for upper text in the hole. Default value 1.0f.

```c#
var donutChart = new DonutChart
{
   HolePrimaryTextScale = 0.5f,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HolePrimaryTextScale="0.5f"
   ... />
```

## HoleSecondaryTextScale Property

A `float` value representing scale for lower text in the hole. Default value 1.0f.

```c#
var donutChart = new DonutChart
{
   HoleSecondaryTextScale = 0.5f,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HoleSecondaryTextScale="0.5f"
   ... />
```

## HoleColor Property

A `Maui.Graphics.Color` value representing color of the hole inside the circle. Default value `Colors.Transparent`.

```c#
var donutChart = new DonutChart
{
   HoleColor = Colors.Black,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HoleColor="Black"
   ... />
```

## HolePrimaryTextColor Property

A `Maui.Graphics.Color` value representing color for upper text in the hole. Default value `Colors.Black`.

```c#
var donutChart = new DonutChart
{
   HolePrimaryTextColor = Colors.Red,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HolePrimaryTextColor="Red"
   ... />
```

## HoleSecondaryTextColor Property

A `Maui.Graphics.Color` value representing color for lower text in the hole. Default value `Colors.Black`.

```c#
var donutChart = new DonutChart
{
   HoleSecondaryTextColor = Colors.Red,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HoleSecondaryTextColor="Red"
   ... />
```
 
## OuterRadius Property

A `float` value representing radius value of the circle in DUI. Return value in pixels. Default value 100.0f.

```c#
var donutChart = new DonutChart
{
   OuterRadius = 50.0f,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  HoleSecondaryTextColor="50.0f"
   ... />
```

## LineToCircleLength Property

A `float` value representing length of the line from description circles to donut chart in DUI. Return value in pixels. Default value 10.0f.

```c#
var donutChart = new DonutChart
{
   LineToCircleLength = 50.0f,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  LineToCircleLength="50.0f"
   ... />
```

## DescriptionCircleRadius Property

A `float` value representing description circles radius in DUI. Return value from 0 to value in pixels. Default value 20.0f.

```c#
var donutChart = new DonutChart
{
   DescriptionCircleRadius = 50.0f,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  DescriptionCircleRadius="50.0f"
   ... />
```

## SeparatorsWidth Property

A `float` value representing width of the separators lines for the donut chart, description circles, segments, line from description circles to donut chart in DUI. Return value from 0 to value in pixels. Default value 2.0f.

```c#
var donutChart = new DonutChart
{
   SeparatorsWidth = 50.0f,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  SeparatorsWidth="50.0f"
   ... />
```

## SeparatorsColor Property

A `Maui.Graphics.Color` value representing color of the separators lines for the donut chart, description circles, segments, line from description circles to donut chart. Return value from 0 to value in pixels. Default value `Colors.Black`.

```c#
var donutChart = new DonutChart
{
   SeparatorsColor = Colors.Red,
   ...
};
```

or

```xaml
<donutChartControl:DonutChart
  SeparatorsColor="Red"
   ... />
```

***

# BaseDonutChartItem

## Description

Base for `DonutChartControl` segment.

***
## Properties

### Value

A `float` value representing value of the donut chart item segment.

### SectionHexColorStart

A `string` value representing section initial gradient color in hex format. If you don't want to use a gradient, just set the "start" and "end" colors to the same value. 

### SectionHexColorEnd

A `string` value representing section initial gradient color in hex format. If you don't want to use a gradient, just set the "start" and "end" colors to the same value. 

### IconBytes
A `byte[]` value representing byte of array containing icon data. 

***