# General
The `Runtime Configuration Menu` is a menu so that the setting of code cities can be changed during runtime.<br/>
It can be opened through the shortcut `K`.

# Attributes and Properties
All public attributes are automatically displayed in the menu.

To specify the tab in which the attribute appears, it needs to be annotated with the `RuntimeTab` attribute.
```C#
[Tooltip("Settings for the edge layout."), TabGroup(EdgeFoldoutGroup), RuntimeTab(EdgeFoldoutGroup)]
public EdgeLayoutAttributes EdgeLayoutSettings = new();
```

![edge_layout_settings](https://github.com/uni-bremen-agst/SEE/assets/50866361/7483cfa2-5a22-4e83-ac47-7e7d9ef1c24b)

Remarks:
* Only attributes directly inside a `city`-class need to be annotated.
    * nested attributes are automatically added inside the same tab
    * without a `RuntimeTab` attribute it will be added to the `Misc` tab
* The attribute `TabGroup` specifies the tab group in the unity editor.

## Buttons
To create a configuration button on the right side of the menu a method can be annotated with the `RuntimeButtonAttribute`.
```C#
[Button(ButtonSizes.Small)]
[ButtonGroup(ConfigurationButtonsGroup), RuntimeButton(ConfigurationButtonsGroup, "Load Configuration")]
[PropertyOrder(ConfigurationButtonsGroupLoad)]
public void LoadConfiguration()
{
    Load(ConfigurationPath.Path);
}
```
![config_buttons](https://github.com/uni-bremen-agst/SEE/assets/50866361/9aaf1b39-50bb-4772-be45-22f3c6b54df7)