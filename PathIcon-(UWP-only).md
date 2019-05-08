The `PathIcon` controls can be used for controls which needs an `IconElement` derived element for their `Icon` property like the `NavigationViewItem`.

```xaml
<NavigationViewItem>
    <NavigationViewItem.Icon>
        <iconPacks:PathIconTypicons Kind="ThumbsUp" />
    </NavigationViewItem.Icon>
</NavigationViewItem>
<NavigationViewItem>
    <NavigationViewItem.Icon>
        <iconPacks:PathIconFontAwesome Kind="FlagSolid" />
    </NavigationViewItem.Icon>
</NavigationViewItem>
```

Note: The PathIconFeatherIcons is currently not available, because the path data uses stroke releated data instead fill data. It is not possible to set any stroke related data on the PathIcon control.
