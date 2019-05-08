The MarkupExtension class names had to be renamed, cause the old ones doesn't worked well with the Visual Studio Designer (#29, #30).

**Before**

```xaml
<Button Content="{iconPacks:PackIconFontAwesome Kind=StarRegular}" />
```

**Now**

```xaml
<Button Content="{iconPacks:FontAwesome Kind=StarRegular}" />
```
