# Tags

Available since Blazing Story v1.0.0-preview.104.

```razor
<Stories TComponent="Button" Tags="beta, version:1.2.0">
    <Story Name="Default">...</Story>
    <Story Name="Primary" Tags="!beta, new">...</Story>
</Stories>
```

- `Tags` is one string of comma-separated tags. Do not write a collection such as `@(["beta"])`.
- A story inherits the tags of its `<Stories>`. A tag that starts with `!` removes an inherited tag. In the example above, "Primary" has `version:1.2.0` and `new`.
- If the component class has the `[Obsolete]` attribute, Blazing Story adds the `deprecated` tag by itself. `Tags="!deprecated"` removes it.

## Badges

These tags show a badge next to the item in the sidebar and in the toolbar by default. `new`, `alpha`, `beta`, `rc`, `experimental`, `deprecated`, `outdated`, `danger`, `code-only`, and any tag that starts with `version:` or `v:` (the badge shows the part after the colon). Other tags are allowed, but they show no badge.

## Tag filter

Since v1.0.0-preview.105, the sidebar has a tag filter menu. It lists every tag of the stories, including the tags that show no badge. So a tag such as `forms` is useful to group stories for the filter, even though it shows no badge.

- Do not use `$docs` as a tag. The filter menu uses this name for its "Documentation" item, which selects the Docs pages and the custom pages.
