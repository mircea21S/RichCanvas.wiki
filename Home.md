# Welcome to the RichCanvas!

> [!IMPORTANT]
> You are reading the docs for [RichCanvas v3.0.0 or greater](). Versions before v3.0.0 will not be actively maintained anymore. [Old documentation](Home-v2.4.2) will still be available for a while as well as the [code](https://github.com/mircea21S/RichCanvas/tree/v2.4.2) for anyone still interested.
> 
> For migrating to v3.0.0 please refer to the [changelog]() or read the current updated docs.
>
> Please update to v3.0.0 in order to keep up with new features, improvements or bug fixes coming with next versions. 

RichCanvas is a WPF control that aims to deliver an enhanced and [performant](RichCanvas-Performance-Overview) Canvas control with [built-in features](RichCanvas-Overview) like panning, zooming, scrolling, drawing while also being able to hold [items](RichCanvasContainer-Overview) which can be selected and dragged.

RichCanvas is designed to work with MVVM.

### Requirements
![IDE](https://img.shields.io/badge/VS%202019%20OR%20GREATER-informational?logo=&style=for-the-badge&logoColor=333333&color=c69af3)

![](https://img.shields.io/badge/FRAMEWORK%204.7.2-purple?style=for-the-badge&logo=dotnet) ![](https://img.shields.io/badge/FRAMEWORK%204.8-purple?style=for-the-badge&logo=dotnet) ![.NET](https://img.shields.io/static/v1?label=%20&message=CORE%203.1&color=5C2D91&style=for-the-badge&logo=.net) ![.NET](https://img.shields.io/static/v1?label=%20&message=5&color=5C2D91&style=for-the-badge&logo=.net) ![.NET](https://img.shields.io/static/v1?label=%20&message=6&color=5C2D91&style=for-the-badge&logo=.net) ![.NET](https://img.shields.io/static/v1?label=%20&message=8&color=5C2D91&style=for-the-badge&logo=.net) ![.NET](https://img.shields.io/static/v1?label=%20&message=9&color=5C2D91&style=for-the-badge&logo=.net)

![C#](https://img.shields.io/static/v1?label=%20&message=8.0&color=239120&style=for-the-badge&logo=c-sharp)

### Install RichCanvas from Nuget
[![Download Package](https://img.shields.io/nuget/v/RichCanvas?label=Download&logo=nuget&style=for-the-badge)](https://www.nuget.org/packages/RichCanvas/)

```xml
Install-Package RichCanvas
```

### Quick start

Decalre the namespace: ```xmlns:rc="clr-namespace:RichCanvas;assembly=RichCanvas"```

Use the following XAML:
```xml
<rc:RichCanvas Background="AliceBlue" />
```

> [!IMPORTANT]
> Set a Background on the RichCanvas control in order to become hit-testable.

Now you have a canvas with panning, zooming, scrolling and selecting.

### Common XAML structure for MVVM:

```xml
<rc:RichCanvas ItemsSource="{Binding Items}">
    <rc:RichCanvas.ItemContainerStyle>
        <Style TargetType="rc:RichCanvasContainer">

            <Setter Property="Top"
                    Value="{Binding Top, Mode=TwoWay}" />

            <Setter Property="Left"
                    Value="{Binding Left, Mode=TwoWay}" />

            <Setter Property="Width"
                    Value="{Binding Width, Mode=TwoWay}" />

            <Setter Property="Height"
                    Value="{Binding Height, Mode=TwoWay}" />

            <Style.Triggers>
                <Trigger Property="IsSelected"
                         Value="True">
                    <Setter Property="Opacity"
                            Value="0.6" />
                </Trigger>
            </Style.Triggers>
        </Style>
    </rc:RichCanvas.ItemContainerStyle>
</rc:RichCanvas>
```