# Item label component

Since v1.0.0-preview.104. An item label is rendered next to the caption of each sidebar item for which its `match` function returns `true`.

If the user only wants a colored badge for a tag, such as `internal`, an addon is not needed. Register a `TagBadgeOptions` instead. See https://blazingstory.github.io/docs/story-tags-and-badges for an example.

## Component

The component implements `IItemLabel` (in `BlazingStory.Addons`), and receives the item and the place where it is rendered.

```razor
@using BlazingStory.Abstractions
@using BlazingStory.Addons
@using BlazingStory.ToolKit.Icons
@implements IItemLabel

<ColorBadge Text="Internal" Color="BadgeColor.Grey" />

@code {
    [Parameter] public INavigationItem Item { get; set; } = default!;
    [Parameter] public ItemLabelLocation Location { get; set; }
}
```

- Both `Item` and `Location` must have `[Parameter]`. The compiler does not check it, and a missing `[Parameter]` fails at run time.
- `Location` is `ItemLabelLocation.NavigationTree` in the sidebar tree, and `ItemLabelLocation.NavigationList` in the search results and the history.
- `Item` is an `INavigationItem`. It can be a folder, a component, a Docs page, a story, or a custom page. Read [story-api.md](story-api.md) for its members.
- Keep the label small, such as one `ColorBadge` (see [toolkit.md](toolkit.md)). Scoped CSS is **not supported**.
- The built-in Tag Badges addon uses an item label and a toolbar content that reads `INavigationItem`. See https://github.com/jsakamoto/BlazingStory/tree/main/BlazingStory.Addons.BuiltIns/TagBadges
- An exception in an item label stops the whole navigation tree of the sidebar, or the whole list of the search results or the history. So do not let it throw.

## Registration

```csharp
builder.AddItemLabel<MyFeatureItemLabel>(order: 1000,
    match: (item, location) => item.Tags.Contains("internal"));
```

- `match` is a `Func<INavigationItem, ItemLabelLocation, bool>`. Blazing Story calls it for every item of the sidebar, including the items inside collapsed folders. Keep it cheap, for example a check of `item.Tags` or `item.Type`.
- `match` cannot read services. If the label depends on settings, return `true` for every item that may need it. Then read the settings in the component, and render nothing when there is nothing to show.
- Add `using BlazingStory.Abstractions;` to the addon class when the `match` lambda names `NavigationItemType`.
