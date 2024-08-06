# Description

`RadialProgressBar` is a radial progres bar with wide range of customizations.

***

# Examples

![AndRaidRadialProgressBardemo](https://github.com/chuvakpavel/Com.Igniscor.Maui/blob/main/WikiFiles/RadialProgressBar/GradientRadialProgressBarExperementAndroid.gif)
![IOSRadialProgressBardemo](https://github.com/chuvakpavel/Com.Igniscor.Maui/blob/main/WikiFiles/RadialProgressBar/GradientRadialProgressBarExperementIOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<radialProgressBarControl:RadialProgressBar
                    SweepAngle="{Binding SweepAngle}"
                    StartAngle="{Binding StartAngle}"
                    PercentageValue="{Binding PercentageValue}"
                    BarWidth="{Binding BarWidth}"
                    StartColor="#E7FD8C"
                    EndColor="#91C035"
                    StartBackgroundColor="#FB0003"
                    EndBackgroundColor="#1D00FB"
                    WidthRequest="310"
                    HeightRequest="310"/> 
```
</p>
</details>

***

# Propertes

## StartAngle Property

A `float` value representing start angel from where starts filing of the progress bar. Default value 0.0f.

```c#
var progressBar = new RadialProgressBar
{
   StartAngle = 180f,
   ...
};
```
or
```xaml
<progressBars:RadialProgressBar
   StartAngle="180f"
   ... />
```

## SweepAngle Property

A `float` value representing the angle of the arc. Default value 90f.

```c#
var progressBar = new RadialProgressBar
{
   SweepAngle= 360f,
   ...
};
```
or
```xaml
<progressBars:RadialProgressBar
   SweepAngle="360f"
   ... />
```

## PercentageValue Property

A `float` value representing the progress bar filling from 0 to 1. Default value 0.0f.

```c#
var progressBar = new RadialProgressBar
{
   PercentageValue= 0.5f,
   ...
};
```
or
```xaml
<progressBars:RadialProgressBar
   PercentageValue="0.5f"
   ... />
```

## BarWidth Property

Gradient colors for progress and background. If you don't want to use a gradient, just set the "start" and "end" colors to the same value. Expected `Maui.Graphics.Color`.

```c#
var progressBar = new RadialProgressBar
{
   StartColor = Color.Yellow,
   EndColor = Color.Red,
   StartBackgroundColor="#FB0003",
   EndBackgroundColor="#1D00FB",
   ...
};
```
or
```xaml
<progressBars:RadialProgressBar
   StartColor="Yellow"
   EndColor="Red"
   StartBackgroundColor="#FB0003"
   EndBackgroundColor="#1D00FB"
   ... />
```


***