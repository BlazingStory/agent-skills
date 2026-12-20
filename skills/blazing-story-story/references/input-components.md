# Input components derived from `InputBase<T>`

Read this when the target component derives from `InputBase<T>`, such as `InputText`, `InputNumber<T>`, or `InputSelect<T>`.

Such a component throws at its first render unless it gets `ValueExpression`. The Controls panel cannot provide an expression, so `<MyTextField @attributes="context.Args" />` alone fails. Bind the component to a field of the stories file with `@bind-Value` instead, inside an `EditForm`.

```razor
<Stories TComponent="TextField">
    <ArgType For="_ => _.Value" Hidden="true" />
    <ArgType For="_ => _.ValueChanged" Hidden="true" />
    <ArgType For="_ => _.ValueExpression" Hidden="true" />

    <Story Name="Default">
        <Template>
            <EditForm Model="_model" Context="editContext">
                <DataAnnotationsValidator />
                <TextField @bind-Value="_model.Title" @attributes="context.Args" />
            </EditForm>
        </Template>
    </Story>
</Stories>

@code {
    private readonly Entry _model = new();
}
```

- `@bind-Value` sets `Value`, `ValueChanged`, and `ValueExpression`. Hide these three parameters, because the Controls panel cannot edit them in a useful way.
- Set the initial value in the model of the `@code` block, not with `<Arg For="_ => _.Value">`. An `<Arg>` value comes through `context.Args` after `@bind-Value`, so it would win over the bound value on every render.
- The value typed in the canvas reaches the field of the model, so validation works.
- Add `DataAnnotationsValidator` only when the story should show validation messages. Use the model class that the app already uses with the component when there is one, so that its validation attributes apply.
- `Context="editContext"` on `EditForm` is needed, because `<Template>` already uses the name `context` (RZ9999).
- Keep `@attributes="context.Args"`, so that the other parameters of the component, such as a `Label` parameter, still come from the Controls panel.
