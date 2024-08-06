# Description

`GradientProgressBar` is a simple, highly customizable progress bar.

`DetailedGradientProgressBar` inherits from GradientProgressBar and adds text.

***

# Examples

Horizontal:

![AndProgressBardemo](https://github.com/chuvakpavel/Com.Igniscor.Maui/blob/main/WikiFiles/ProgressBar/GradientProgressBarHorizontalExperementAndroid.gif)
![IOSProgressBardemo](https://github.com/chuvakpavel/Com.Igniscor.Maui/blob/main/WikiFiles/ProgressBar/GradientProgressBarHorizontalExperementIOS.gif)

<details>
<summary>See code DetailedProgressBar</summary>
<p>

```xaml
 <progressBarControl:DetailedGradientProgressBar
    Orientation="Horizontal"
    PercentageValue="{Binding PercentageValue}"
    OuterCornerRadius="{Binding OuterCornerRadius}"
    InnerCornerRadius="{Binding InnerCornerRadius}"
    FontSize="{Binding FontSize}"
    PrimaryTextColor="Black"
    SecondaryTextColor="White"
    StartProgressColor="#E7FD8C"
    EndProgressColor="#91C035"
    StartBackgroundColor="#1D00FB"
    EndBackgroundColor="#FB0003"
    HeightRequest="100"/>
```

</p>
</details>

<details>
<summary>See code ProgressBar</summary>
<p>

```xaml
 <progressBarControl:GradientProgressBar
    Orientation="Horizontal"
    PercentageValue="{Binding PercentageValue}"
    OuterCornerRadius="{Binding OuterCornerRadius}"
    InnerCornerRadius="{Binding InnerCornerRadius}"
    StartProgressColor="#E7FD8C"
    EndProgressColor="#91C035"
    StartBackgroundColor="#1D00FB"
    EndBackgroundColor="#FB0003"
    HeightRequest="100"
    Grid.Row="1" />
```

</p>
</details>

Vertical:

![AndProgressBardemo](https://github.com/chuvakpavel/Com.Igniscor.Maui/blob/main/WikiFiles/ProgressBar/GradientProgressBarVerticalExperementAndroid.gif)
![IOSProgressBardemo](https://github.com/chuvakpavel/Com.Igniscor.Maui/blob/main/WikiFiles/ProgressBar/GradientProgressBarVerticalExperementIOS.gif)

<details>
<summary>See code DetailedProgressBar</summary>
<p>

```xaml
  <progressBarControl:DetailedGradientProgressBar
     Orientation="Vertical"
     PercentageValue="{Binding PercentageValue}"
     OuterCornerRadius="{Binding OuterCornerRadius}"
     InnerCornerRadius="{Binding InnerCornerRadius}"
     FontSize="{Binding FontSize}"
     PrimaryTextColor="Black"
     SecondaryTextColor="White"
     EndProgressColor="#E7FD8C"
     StartProgressColor="#91C035"
     EndBackgroundColor="#1D00FB"
     StartBackgroundColor="#FB0003"
     HorizontalOptions="Center"
     HeightRequest="400"
     WidthRequest="100"/>
```

</p>
</details>

<details>
<summary>See code ProgressBar</summary>
<p>

```xaml
  <progressBarControl:GradientProgressBar
    Orientation="Vertical"
    PercentageValue="{Binding PercentageValue}"
    OuterCornerRadius="{Binding OuterCornerRadius}"
    InnerCornerRadius="{Binding InnerCornerRadius}"
    EndProgressColor="#E7FD8C"
    StartProgressColor="#91C035"
    EndBackgroundColor="#1D00FB"
    StartBackgroundColor="#FB0003"
    HorizontalOptions="Center"
    HeightRequest="400"
    WidthRequest="100"/>
```

</p>
</details>

***

# Propertes

## GradientProgressBar

### Orientation property  
  
A `ProgressBarControl.ProgressBarOrientation` value representing Orientation of the progress bar. The default value Horizontal.

```c#
var progressBar = new GradienProgressBar
{
   Orientation = rogressBarOrientation.Horizontal,
   ...
};
```
or
```xaml
<progressBars:GradienProgressBar
   Orientation="Horizontal"
   ... />
```

### PecentageValue property    
A `float` value representing the progress bar filling from 0 to 1. Default value 0.0f.

```c#
var progressBar = new GradienProgressBar
{
   PercentageValue = 0.25f,
   ...
};
```
or
```xaml
<progressBars:GradienProgressBar
   PercentageValue="0.25f"
   ... />
```

### OuterCornerRadius Property    
A `float` value representing the corner radius for the background stripe. Default value 5f

```c#
var progressBar = new GradienProgressBar
{
   OuterCornerRadius = 10f,
   ...
};
```
or
```xaml
<progressBars:GradienProgressBar
   OuterCornerRadius="10f"
   ... />
```

### InnerCornerRadiusProperty    
A `float` value representing the corner radius to fill the progress bar with.

```c#
var progressBar = new GradienProgressBar
{
   InnerCornerRadiusProperty = 10f,
   ...
};
```
or
```xaml
<progressBars:GradienProgressBar
   InnerCornerRadiusProperty="10f"
   ... />
```


### Colors Bindable Properties    
Gradient colors for text, progress, background. If you don't want to use a gradient, just set the "start" and "end" colors to the same value. Expected `Maui.Graphics.Color`.

```c#
var progressBar = new GradienProgressBar
{
   StartBackgroundColor = Colors.DarkOliveGreen,
   EndBackgroundColor = Colors.Red,
   StartProgressColor = Colors.Yellow,
   EndProgressColor = Colors.Black,
   ...
};
```
or
```xaml
<progressBars:GradienProgressBar
  StartBackgroundColor="DarkOliveGreen"
   EndBackgroundColor="Red"
   StartProgressColor="Yellow"
   EndProgressColor="Black"
   ... />
```

## DetailedGradientProgressBar

### FontSize property

A `float` value representing the size of the font. Default value 12f.

```c#
var progressBar = new DetailedGradientProgressBar
{
   FontSize = 15f,
   ...
};
```
or
```xaml
<progressBars:DetailedGradientProgressBar
   FontSize="15f"
   ... />
```

### StringFormat property
A `string` value representing the format of the progress bar string. Default value "{0:0%}".

```c#
var progressBar = new DetailedGradientProgressBar
{
   StringFormat = "{0:P3}",
   ...
};
```
or
```xaml
<progressBars:DetailedGradientProgressBar
   StringFormat="{0:P3}"
   ... />
```

### Colors Bindable Properties    
Gradient colors for text, progress, background. If you don't want to use a gradient, just set the "Primary" and "Secondary" colors to the same value. Expected `Maui.Graphics.Color`.

```c#
var progressBar = new GradienProgressBar
{
   PrimaryTextColor = Colors.DarkOliveGreen,
   SecondaryTextColor = Colors.Red,
   ...
};
```
or
```xaml
<progressBars:GradienProgressBar
   PrimaryTextColor="DarkOliveGreen"
   SecondaryTextColor="Red"
   ... />
```

***

# ProgressBarOrientation

## Description

Enum to define the orientation of the progress bar.

## Possible value

 Horizontal - default value

 Vertical

***