# Values that need care with `<Arg>`

Read this when a parameter needs one of the values below.

The preview runs the same story file as the Controls panel, so it already has the initial values of the story. Blazing Story sends it only the arguments that the user changed in the Controls panel, as text. Up to v1.0.0-preview.109, it sent every argument as text, and some values did not survive this.

| Value | Since v1.0.0-preview.110 | Older versions |
|---|---|---|
| An array or a list of objects of a class or a record, such as `List<Person>` | `<Arg>` | Markup. With `<Arg>`, every item is `null` in the preview. |
| `RenderFragment` content with event handlers, such as a button with `@onclick` | `<Arg>` | Markup. With `<Arg>`, a click does nothing. |
| `RenderFragment` content with a component that injects a service, such as `NavLink` | `<Arg>` | Markup up to v1.0.0-preview.108. With `<Arg>`, the story does not open. |
| A `RenderFragment<T>` parameter, such as the row template of a list | Markup | Markup |

"Markup" means the component tag inside `<Template>`.

The Controls panel and the "Show code" view render a `RenderFragment<T>` with the default value of `T`. When `T` is a class, this value is `null`, so a fragment that reads its members throws. This causes an error on the Docs page, and it can stop the whole app in older versions. `Hidden="true"` does not prevent it.

## Example

`Items` is a `List<Person>`, `Footer` is a `RenderFragment`, and `RowTemplate` is a `RenderFragment<Person>`.

```razor
<Stories TComponent="PersonList">
    <ArgType For="_ => _.Items" Hidden="true" />
    <ArgType For="_ => _.RowTemplate" Hidden="true" />

    <Story Name="Default">
        <Arguments>
            <Arg For="_ => _.Items" Value="_people" />
            <Arg For="_ => _.Footer" Value="_footer" />
        </Arguments>
        <Template>
            <PersonList @attributes="context.Args">
                <RowTemplate Context="person"><b>@person.Name</b></RowTemplate>
            </PersonList>
        </Template>
    </Story>
</Stories>

@code {
    private readonly List<Person> _people = [new() { Name = "Alice" }, new() { Name = "Bob" }];

    private int _count;
    private RenderFragment _footer => @<button @onclick="() => _count++">Clicked @_count</button>;
}
```

For an older version, remove the two `<Arg>` elements, and write `Items="_people"` and `<Footer>...</Footer>` in the markup too.

## Notes

- Hide a list of objects with `Hidden="true"` (since v1.0.0-preview.103). The Controls panel shows buttons to add and remove items, but they have no effect on the preview.
- Write a `RenderFragment` with an event handler as a property (`=>`), not as a field (`=`). A field does not compile (CS0236 or CS0027).
- When the user edits such a `RenderFragment` in the Controls panel, its event handlers stop working until the arguments are reset.
- The Controls panel cannot change a value in the markup, so hide that parameter too. Do not also set it with `<Arg>`.
- In the markup, give the context of a `RenderFragment<T>` another name, such as `Context="person"`, because `<Template>` already uses the name `context` (RZ9999).
