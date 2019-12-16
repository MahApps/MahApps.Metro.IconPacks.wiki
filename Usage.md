If you want all icons together then just [[install|Install]] the `MahApps.Metro.IconPacks` NuGet package, or one of the separate NuGet packages.

```xaml
<StackPanel>
  <iconPacks:PackIconBoxIcons Kind="LogosApple" />
  <iconPacks:PackIconEntypo Kind="Adjust" />
  <iconPacks:PackIconEvaIcons Kind="AlertTriangleOutline" />
  <iconPacks:PackIconFeatherIcons Kind="AlertTriangle" />
  <iconPacks:PackIconFontAwesome Kind="AddressBookRegular" />
  <iconPacks:PackIconIonicons Kind="AnalyticsiOS" />
  <iconPacks:PackIconJamIcons Kind="Anchor" />
  <iconPacks:PackIconMaterial Kind="AccessPoint" />
  <iconPacks:PackIconMaterialDesign Kind="AccessAlarm" />
  <iconPacks:PackIconMaterialLight Kind="Alarm" />
  <iconPacks:PackIconMicrons Kind="Audio" />
  <iconPacks:PackIconModern Kind="Alert" />
  <iconPacks:PackIconOcticons Kind="Archive" />
  <iconPacks:PackIconPicolIcons Kind="Accept" />
  <iconPacks:PackIconRPGAwesome Kind="AlienFire" />
  <iconPacks:PackIconSimpleIcons Kind="AdobeCreativeCloud" />
  <iconPacks:PackIconTypicons Kind="Anchor" />
  <iconPacks:PackIconUnicons Kind="AccessibleIconAlt" />
  <iconPacks:PackIconWeatherIcons Kind="DayCloudy" />
  <iconPacks:PackIconZondicons Kind="Anchor" />
```

### Namespace

The `Xaml` namespace for all is:

```xaml
xmlns:iconPacks="http://metro.mahapps.com/winfx/xaml/iconpacks"
```

and for the `UWP`:

```xaml
xmlns:iconPacks="using:MahApps.Metro.IconPacks"
```

### WPF Sample

```xaml
<Window x:Class="IconPacksTest.App"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:iconPacks="http://metro.mahapps.com/winfx/xaml/iconpacks"
        Title="IconPacks" Height="300" Width="300">

   <Grid>
     <iconPacks:PackIconMaterial Kind="EmoticonCool" VerticalAlignment="Center" HorizontalAlignment="Center" />
   </Grid>

</Window>
```

### UWP Sample

```xaml
<Page x:Class="MahApps.Metro.IconPacks.Test.App.MainPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
      xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
      xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
      xmlns:iconPacks="using:MahApps.Metro.IconPacks"
      mc:Ignorable="d">

    <Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
        <iconPacks:PackIconFontAwesome Width="32"
                                       Height="32"
                                       HorizontalAlignment="Center"
                                       VerticalAlignment="Center"
                                       Kind="AddressBookRegular" />
    </Grid>

</Page>
```
