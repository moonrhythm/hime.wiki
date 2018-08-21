Global is a `map[interface{}]interface{}` acts like app's constant storage.

Data can be added to global via `app.Globals`

```go
app := hime.New()

app.Globals(hime.Globals{
	"AppName":    "HimeExample",
	"AppVersion": "1.0.0",
})
```

For retrieve data via app using `app.Global`

```go
fmt.Printf("%s: %s\n", app.Global("AppName"), app.Global("AppVersion"))
```

For retrieve data via context using `ctx.Global`

```go
func version(ctx *hime.Context) error {
	return ctx.String("%s: %s", ctx.Global("AppName"), ctx.Global("AppVersion"))
}
```

Hime will inject template func to retrieve global data inside template

```html
<h1>{{global "AppName"}}: {{global "AppVersion"}}</h1>
```