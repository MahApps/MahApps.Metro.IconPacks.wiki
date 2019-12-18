The `PathIcon` controls can be used for controls which needs an `IconElement` derived element for their `Icon` property like the `NavigationViewItem`.

```xaml
<NavigationView PaneDisplayMode="Left" IsBackButtonVisible="Collapsed">
    <NavigationView.MenuItems>
        <NavigationViewItem Content="It works...">
            <NavigationViewItem.Icon>
                <iconPacks:PathIconTypicons Kind="ThumbsUp" />
            </NavigationViewItem.Icon>
        </NavigationViewItem>
        <NavigationViewItem Content="Cool">
            <NavigationViewItem.Icon>
                <iconPacks:PathIconFontAwesome Kind="FlagSolid" Foreground="Crimson" />
            </NavigationViewItem.Icon>
        </NavigationViewItem>
    </NavigationView.MenuItems>
</NavigationView>
```

![2019-12-18_09h46_25](https://user-images.githubusercontent.com/658431/71070626-74a6bd80-217b-11ea-9451-f0bdf1baf60c.png)

![2019-12-18_09h46_38](https://user-images.githubusercontent.com/658431/71070638-77a1ae00-217b-11ea-9d37-0fe92d226e1f.png)

Note: The `PathIconFeatherIcons` is currently not available, because the path data uses stroke releated data instead fill data. It's not possible to set any stroke related data on the `PathIcon` control.
