# Settings tab component

Since v1.0.0-preview.109. A settings tab is a tab of the settings page, shown after the built-in tabs "About", "Release notes", and "Keyboard shortcuts". The caption and the URL of the tab come from `AddSettingsTab`, not from the component.

## Component

It is a normal Blazor component.

```razor
@using BlazingStory.ToolKit.Buttons

<PageTitle>Team Links</PageTitle>

<header>Team Links</header>

<p>Useful links for the members of this project.</p>

<SquareButton Href="https://example.com/design-guide" Target="_blank">Design guide</SquareButton>
```

- The component can inject the services of the app with `@inject`. It needs only the `@using` lines of these services and of the ToolKit components it uses.
- It does not receive `Story`, `ViewMode`, or `GlobalArguments`, because no story is open on the settings page.
- A settings tab cannot write to `GlobalArguments`, so it has no direct way to send a value to the other parts of the addon. If they need the value, save it in a place that they can read. Choose the place that fits the setting. For example, `localStorage` keeps the value in the browser, a scoped service of the app keeps it only until the page is reloaded, and a web API can share it with the whole team.
- The toolbar is not shown on the settings page. Its contents are created again when the user goes back to a story, so they can read the saved value when they are initialized. If a preview decorator needs the value, one way is to let a toolbar content write it to `GlobalArguments`.
- Do not use `<PanelTitle>`.
- A `<header>` element gets the same heading style as on the built-in tabs. `<PageTitle>` sets the title of the browser tab.
- Scoped CSS is **not supported**. See "Styling" in SKILL.md.
- An exception while rendering, in a lifecycle method, or in an event handler stops only this page. It shows "This page stopped because of an error." and a Retry button. Opening another tab also clears the error. As with panels, `Dispose` and `DisposeAsync` must never throw.

## Registration

```csharp
builder.AddSettingsTab<MyFeatureSettingsTab>(order: 1000,
    name: "my-feature", caption: "My Feature");
```

- `order` is compared only with the tabs of other addons. The three built-in tabs always come first, whatever the value is.
- `name` is the name in the URL. For example, `my-feature` opens at `?path=/settings/my-feature`. It must be different from the names of all the other tabs, including `about`, `release-notes`, `shortcuts`, and `mcpserver`. Blazing Story does not check this. When two tabs have the same name, the first one is shown for both.
- `caption` is the text of the tab. Blazing Story also adds an item with this text to the settings menu, without an icon or a keyboard shortcut. Do not write code for the menu item.
- There is no `match`, because the tab does not depend on a story or a `ViewMode`.
