If you want all icons together then just install the `MahApps.Metro.IconPacks` NuGet package, or install one of the separate NuGet packages.

```xaml
<StackPanel>
  <iconPacks:PackIconMaterial Kind="EmoticonCool" />
  <iconPacks:PackIconMaterialLight Kind="Heart" />
  <iconPacks:PackIconMaterialDesign Kind="DirectionsBike" />
  <iconPacks:PackIconFontAwesome Kind="FontAwesomeBrands" />
  <iconPacks:PackIconOcticons Kind="MarkGithub" />
  <iconPacks:PackIconModern Kind="ThumbsUp" />
  <iconPacks:PackIconEntypo Kind="EmojiHappy" />
  <iconPacks:PackIconSimpleIcons Kind="StackOverflow" />
  <iconPacks:PackIconWeatherIcons Kind="DaySunny" />
  <iconPacks:PackIconTypicons Kind="Lightbulb" />
  <iconPacks:PackIconFeatherIcons Kind="Anchor" />
  <iconPacks:PackIconIonicons Kind="BeerMD" />
  <iconPacks:PackIconJamIcons Kind="BirthdayCake" />
  <iconPacks:PackIconUnicons Kind="GrinTongueWinkAlt" />
</StackPanel>
```

### Namespace

The `Xaml` namespace for all icon packs is:

```xaml
xmlns:iconPacks="http://metro.mahapps.com/winfx/xaml/iconpacks"
```

and for the `UWP` packages:

```xaml
xmlns:iconPacks="using:MahApps.Metro.IconPacks"
```
