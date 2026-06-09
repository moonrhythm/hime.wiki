Component can be used to render inside template, or render as standalone html (for [htmx](https://htmx.org)!).

Component names must be unique. Registering the same name twice (via `ParseComponent`, `ParseComponentFile`, or `Component`) panics.

## Render inside template

```go
t := app.Template()
t.ParseComponent("table-body", `
    {{range .}}
        <tr>
            <td>{{.ID}}</td>
            <td>{{.Name}}</td>
        </tr>
    {{end}}
`)
t.Parse("index", `
    <table>
        <thead>
            <tr>
                <th>ID</th>
                <th>Name</th>
            </tr>
        </thead>
        <tbody>
            {{component "table-body" .List}}
        </tbody>
    </table>
`)
```

## Return standalone html

```go
func tableBody(ctx *hime.Context) error {
    data := getData()
    return ctx.Component("table-body", data)
}
```

## Return using Render

```go
func tableBody(ctx *hime.Context) error {
    data := getData()
    return ctx.Render(`
        {{range .}}
            <tr>
                <td>{{.ID}}</td>
                <td>{{.Name}}</td>
            </tr>
        {{end}}
    `, data)
}
```
