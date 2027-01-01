# BlazingStory.ToolKit components

Use these components to make the addon look like the built-in addons. The stories project already has them (through the `BlazingStory` package). If the addon lives in a separate class library, add the `BlazingStory.ToolKit` package to it.

| Component | Namespace | Parameters | Use for |
|---|---|---|---|
| `<IconButton>` | `BlazingStory.ToolKit.Buttons` | `Icon`, `Title`, `Text`, `Active`, `OnClick`, `Href`, `Target`, `Class`, `FlagStyle` | Toolbar buttons and toggles |
| `<SquareButton>` | `BlazingStory.ToolKit.Buttons` | `OnClick`, `ButtonStyle` (`Default` or `Slim`), `Href`, `Target`, `Disabled` (since v1.0.0-preview.105), child content | Buttons with a caption, such as in a panel |
| `<BasicButton>` | `BlazingStory.ToolKit.Buttons` | `OnClick`, `Title`, `Href`, `Target`, `Class`, `Disabled` (since v1.0.0-preview.105), child content | A plain button or link with dimmed text and no frame |
| `<PopupMenu>` | `BlazingStory.ToolKit.Menus` | `Trigger`, `MenuItems`, `MarginTop`, `CloseOnClick` (since v1.0.0-preview.105), `Class` | Dropdown menus in the toolbar |
| `<MenuItem>` | `BlazingStory.ToolKit.Menus` | `OnClick`, `Active`, `Icon` (since v1.0.0-preview.105), child content | Items inside `<PopupMenu>` |
| `<MenuItemDivider />` | `BlazingStory.ToolKit.Menus` | | A line between groups of menu items |
| `<Badge>` | `BlazingStory.ToolKit.Icons` | `Text` | Count badges, usually inside `<PanelTitle>` |
| `<ColorBadge>` | `BlazingStory.ToolKit.Icons` | `Text` (required), `Color`, `Title` | Small colored status labels, such as in an item label (since v1.0.0-preview.104) |
| `<ImportStyleSheet>` | `BlazingStory.ToolKit.Styles` | `Href`, `Disabled` | Loading or unloading a stylesheet |
| `<ToolBar>`, `<TabButtonGroup>`, `<TabButton>` | `BlazingStory.ToolKit.ToolBar` | `TabButton` has `Active`, `OnClick`, child content | Tab UIs inside a panel |
| `<CornerButton>` | `BlazingStory.ToolKit.Buttons` | `OnClick`, `Class`, child content | A small button in the bottom right corner of a panel, such as "Clear" |
| `<ToggleButton>` | `BlazingStory.ToolKit.Buttons` | `Value` (`bool`), `OnChange` | The on/off switch of the Controls panel |
| `<TextArea>`, `<ColorInput>` | `BlazingStory.ToolKit.Inputs` | `Value` (`string?`), `PlaceHolder`, `OnInput` | Text and color inputs |
| `<NumberInput>` | `BlazingStory.ToolKit.Inputs` | `Value` (`string?`), `PlaceHolder`, `AllowDecimalPoint`, `Required`, `OnInput` | Number input |
| `<Select>`, `<RadioGroup>` | `BlazingStory.ToolKit.Inputs` | `Value`, `Items` (an array), `OnChange`, and `Name` (only `RadioGroup`) | Choosing one of several items |
| `<CodeBlock>` | `BlazingStory.ToolKit.Views` | `CodeText`, `Language` (the default is `"html"`) | Code with syntax highlighting (since v1.0.0-preview.80) |
| `<Separator />`, `<Spacer />` | `BlazingStory.ToolKit.ToolBar` | | Spacing in a toolbar |

`SvgIconType` (in `BlazingStory.ToolKit.Icons`) is the icon of `IconButton`, `SvgIcon`, and `MenuItem`. This is the **complete list** of its values. Do not invent other names.

`Folder`, `Component`, `Document`, `BookmarkHollow`, `ExpandAll`, `CollapseAll`, `Gear`, `Find`, `NavigationBack`, `TrashCan`, `Reload`, `ZoomIn`, `ZoomOut`, `ZoomReset`, `Background`, `Grid`, `ChangeSize`, `Swap`, `Measure`, `Outlines`, `Accessibility`, `ResetOption`, `Reset`, `Chevron`, `Exchange`, `Close`, `CircleClose`, `RightSidePane`, `BottomSidePane`, `OpenNewTab`, `Link`, `FullScreen`, `Check`, `Sidebar`, `CircleInfo`, `ReleaseNotes`, `KeyboardShortcuts`, `GitHub`, and since v1.0.0-preview.105, `Filter`, `Sweep`, `SelectAll`, `Ban`

If no icon fits, use `IconButton` with `Text`, or write your own button markup.

The input components do not support `@bind`. Pass the value to `Value`, and read the new value from the `ChangeEventArgs` of `OnInput` or `OnChange`.

## Saving state in `localStorage`

`BlazingStory.ToolKit.JSInterop` has extension methods of `IJSRuntime`. The built-in addons use them to keep their state after a page reload.

```razor
@using BlazingStory.ToolKit.JSInterop
@inject IJSRuntime JSRuntime

@code {
    private const string StorageKey = "MyFeature.Enabled";
    private bool _enabled;

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (!firstRender) return;
        _enabled = await JSRuntime.GetLocalStorageItemAsync(StorageKey, defaultValue: false);
        StateHasChanged();
    }

    private async Task SaveAsync() => await JSRuntime.SetLocalStorageItemAsync(StorageKey, _enabled);
}
```

A toolbar content must also write the loaded value to `GlobalArguments`, so that the preview decorators receive it. `LoadObjectFromLocalStorageAsync` and `SaveObjectToLocalStorageAsync` do the same for an object, as JSON.

## Popup menu example

This is how the built-in Background addon builds its menu.

```razor
@using BlazingStory.ToolKit.Buttons
@using BlazingStory.ToolKit.Icons
@using BlazingStory.ToolKit.Menus

<PopupMenu MarginTop="6">
    <Trigger>
        <IconButton Icon="SvgIconType.Background"
                    Title="Choose a background"
                    Active="@(_selected != "none")" />
    </Trigger>
    <MenuItems>
        <MenuItem Active="@(_selected == "light")" OnClick="@(() => Select("light"))">Light</MenuItem>
        <MenuItem Active="@(_selected == "dark")" OnClick="@(() => Select("dark"))">Dark</MenuItem>
        <MenuItemDivider />
        <MenuItem OnClick="@(() => Select("none"))">Clear</MenuItem>
    </MenuItems>
</PopupMenu>

@code {
    private string _selected = "none";
    private void Select(string value) => _selected = value;
}
```

The menu closes by itself when an item is clicked. To keep it open, for example for a menu of checkboxes, set `CloseOnClick="false"` on `<PopupMenu>` (since v1.0.0-preview.105). Do not stop the click event in each item for this. The menu still closes on a click outside it and on the Esc key.

To show an icon before the text of an item, set `Icon` of `<MenuItem>` (since v1.0.0-preview.105), such as `<MenuItem Icon="SvgIconType.Check">`. Do not put an `<SvgIcon>` in the child content by hand.

## Disabled buttons

`Disabled` of `<SquareButton>` and `<BasicButton>` (since v1.0.0-preview.105) renders a disabled `<button>`. It is ignored when `Href` is set, because the button is then rendered as a link.

## Badge in a panel title

```razor
@using BlazingStory.Addons
@using BlazingStory.ToolKit.Icons

<PanelTitle>My Log <Badge Text="@_count.ToString()" /></PanelTitle>
```

## Color badge

`ColorBadge` (since v1.0.0-preview.104) is a small rounded label with a colored background. It is not the same as `Badge`, which shows a count in a panel title. The built-in tag badges in the sidebar and the toolbar use `ColorBadge`.

- `Text` is the text of the badge.
- `Color` is a `BadgeColor` (in `BlazingStory.ToolKit.Icons`). This is the **complete list** of its values. `Grey`, `Green`, `Turquoise`, `Blue`, `Purple`, `Pink`, `Red`, `Orange`, `Yellow`. The default is `Grey`.
- `Title` is the tooltip, or `null` for no tooltip.
- The badge changes its colors for the light and the dark color schemes by itself, so you do not need to style it.
- Several `ColorBadge`s in a row have no space between them. Put them in a container with a gap.

```razor
@using BlazingStory.ToolKit.Icons

<span style="display: inline-flex; gap: 4px;">
    <ColorBadge Text="Beta" Color="BadgeColor.Purple" />
    <ColorBadge Text="Internal" Color="BadgeColor.Grey" Title="Only for the team" />
</span>
```
