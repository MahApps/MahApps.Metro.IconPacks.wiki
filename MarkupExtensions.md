### MarkupExtensions (WPF and UWP)

A faster way to get an Icon for any `ContentControl` is to use the PackIcon `MarkupExtension`(s).

If you want e.g. a Button with an Icon from the `PackIconFontAwesome` then you can do this:

```xaml
<Button Content="{iconPacks:FontAwesome StarRegular}" />

<!-- or -->

<Button Content="{iconPacks:FontAwesome Kind=StarRegular}" />
```

![2019-12-18_10h45_01](https://user-images.githubusercontent.com/658431/71074922-78d6d900-2183-11ea-8105-b80be69b0cfe.png)

```xaml
<StackPanel Orientation="Horizontal">
    <Button Content="{iconPacks:BoxIcons Kind=LogosApple}" />
    <Button Content="{iconPacks:Entypo Kind=Adjust}" />
    <Button Content="{iconPacks:EvaIcons Kind=AlertTriangleOutline}" />
    <Button Content="{iconPacks:FeatherIcons Kind=AlertTriangle}" />
    <Button Content="{iconPacks:FontAwesome Kind=AddressBookRegular}" />
    <Button Content="{iconPacks:Ionicons Kind=AnalyticsiOS}" />
    <Button Content="{iconPacks:JamIcons Kind=Anchor}" />
    <Button Content="{iconPacks:Material Kind=AccessPoint}" />
    <Button Content="{iconPacks:MaterialDesign Kind=AccessAlarm}" />
    <Button Content="{iconPacks:MaterialLight Kind=Alarm}" />
    <Button Content="{iconPacks:Microns Kind=Audio}" />
    <Button Content="{iconPacks:Modern Kind=Alert}" />
    <Button Content="{iconPacks:Octicons Kind=Archive}" />
    <Button Content="{iconPacks:PicolIcons Kind=Accept}" />
    <Button Content="{iconPacks:RPGAwesome Kind=AlienFire}" />
    <Button Content="{iconPacks:SimpleIcons Kind=AdobeCreativeCloud}" />
    <Button Content="{iconPacks:Typicons Kind=Anchor}" />
    <Button Content="{iconPacks:Unicons Kind=AccessibleIconAlt}" />
    <Button Content="{iconPacks:WeatherIcons Kind=DayCloudy}" />
    <Button Content="{iconPacks:Zondicons Kind=Anchor}" />
</StackPanel>
```

![2019-12-18_10h55_49](https://user-images.githubusercontent.com/658431/71075849-0c5cd980-2185-11ea-90de-0232228785a0.png)

It's also possible to use some properties of the MarkupExtension like this:

```xaml
<Button Content="{iconPacks:FontAwesome SpinnerSolid, Width=32, Height=32, Spin=True, SpinDuration=3}" />
```

![iconpacks_spinner](https://user-images.githubusercontent.com/658431/71075204-f6024e00-2183-11ea-879d-05d65ee8a5a7.gif)

### Genral (generic) MarkupExtension (only WPF)

There is also a general (generic) MarkupExtension available (only WPF). With this MarkupExtension you can use any IconPack enumeration.

```xaml
<Button Content="{iconPacks:PackIcon {x:Static iconPacks:PackIconMaterialKind.Cookie}, Width=32, Height=32}" />
```

![2019-12-18_10h49_23](https://user-images.githubusercontent.com/658431/71075283-1205ef80-2184-11ea-851e-bf85de70f29d.png)
