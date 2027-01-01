# Values that do not work as an `<Arg>`

Read this when a parameter needs one of the values below.

Blazing Story sends the arguments of a story to the preview as text, and the preview makes the values again from this text. Some values do not survive this.

- **An array or a list of objects of a class or a record**, such as `List<Person>`. The preview gets a list of the same length, but every item is `null`. A component that reads the items then throws. Lists of strings, numbers, `bool`, enums, and dates work.
- **`RenderFragment` content with event handlers**, such as a button with `@onclick`. It arrives as HTML without event handlers, so a click does nothing.
- **A `RenderFragment<T>` parameter**, such as the row template of a list. Blazing Story renders it only once, with the default value of `T`. When `T` is a class, this value is `null`. A fragment that reads its members then throws, and this stops the whole app, also on the Docs page.
- **`RenderFragment` content with a component that injects a service**, such as `NavLink`, up to v1.0.0-preview.108. The story does not open. This works since v1.0.0-preview.109.

Write such a value in the markup of `<Template>` instead. The Controls panel cannot change it there, so hide the parameter with `Hidden="true"` (since v1.0.0-preview.103).

```razor
<Stories TComponent="PersonList">
    <ArgType For="_ => _.Items" Hidden="true" />
    <ArgType For="_ => _.RowTemplate" Hidden="true" />

    <Story Name="Default">
        <Template>
            <PersonList Items="_people" @attributes="context.Args">
                <RowTemplate Context="person"><b>@person.Name</b></RowTemplate>
            </PersonList>
        </Template>
    </Story>
</Stories>

@code {
    private readonly List<Person> _people = [new() { Name = "Alice" }, new() { Name = "Bob" }];
}
```

- Give the context another name, such as `Context="person"`, because `<Template>` already uses the name `context` (RZ9999).
- Do not also set the same parameter with `<Arg>`.
