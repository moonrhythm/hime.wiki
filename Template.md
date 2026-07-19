Hime has a built-in `html/template` loader and renderer.

```go
package main

import (
	"log"

	"github.com/moonrhythm/hime"
)

func main() {
	app := hime.New()

	t := app.Template()
	t.Parse("index", `<h1>Hello, {{.Name}}</h1>`)

	app.Handler(hime.Handler(index))
	app.Address(":8080")
	err := app.ListenAndServe()
	if err != nil {
		log.Fatal(err)
	}
}

func index(ctx *hime.Context) error {
	return ctx.View("index", map[string]any{
		"Name": "Hime",
	})
}
```

## Load template from files

```html
<!-- template/index.tmpl -->
<h1>Hello, {{.Name}}</h1>
```

```go
package main

import (
	"log"

	"github.com/moonrhythm/hime"
)

func main() {
	app := hime.New()

	t := app.Template()
	t.Dir("template")
	t.ParseFiles("index", "index.tmpl")

	app.Handler(hime.Handler(index))
	app.Address(":8080")
	err := app.ListenAndServe()
	if err != nil {
		log.Fatal(err)
	}
}

func index(ctx *hime.Context) error {
	return ctx.View("index", map[string]any{
		"Name": "Hime",
	})
}
```

## Layout

```html
<!-- layout.tmpl -->
{{define "root"}}
<!doctype html>
<title>Hime Example</title>
<div id="app">
	{{template "body" .}}
</div>
{{end}}
```

```html
<!-- template/index.tmpl -->
{{define "body"}}
<h1>Hello, {{.Name}}</h1>
{{end}}
```

```go
t := app.Template()
t.Dir("template")
t.Root("root")
t.ParseFiles("index", "index.tmpl", "layout.tmpl")
```

Use `t.Root()` to set the layout template to look up after parsing.

## Fragments

`ctx.View` can render a single `{{block}}`/`{{define}}` of a view instead of
the whole page, addressed as `"view#fragment"`:

```go
ctx.View("index#body", data) // render only the "body" template of "index"
```

Because of this, `#` is reserved — registering a template or component name
containing it panics at parse time. Fragments render through the same minify
and ETag pipeline as full pages. See [HTMX](./HTMX) for the partial-rendering
workflow this enables.

Output

```html

<!doctype html>
<title>Hime Example</title>
<div id="app">

<h1>Hello, Hime</h1>

</div>

```

## Custom functions

Register template functions with `app.TemplateFunc` / `app.TemplateFuncs`
(available to every template) or `t.Func` / `t.Funcs` (on a single loader).

```go
app.TemplateFunc("upper", strings.ToUpper)
```

```html
<h1>{{upper .Name}}</h1>
```

## Built-in functions

hime registers a few helpers on every template:

- `route` — build a URL from a named [Route](./Route)
- `global` — read a [Global](./Global)
- `param` — build a query param for `route`
- `component` — render a [Component](./Component)
- `dict` — build a map to pass multiple values to a component or partial
  (`html/template` has no map literal)
- `json` — marshal a value to JSON for an inline `<script>` (escapes `<`, `>`, `&`)

```html
{{component "card" (dict "title" .Title "body" .Body)}}

<script>var state = {{json .State}}</script>
```

## Load from embed.FS

Use `t.FS` to load templates from an `embed.FS` instead of from disk:

```go
//go:embed template/*
var files embed.FS

t := app.Template()
t.FS(files)
t.Dir("template")
t.ParseFiles("index", "index.tmpl")
```

---

Next, see how to [Minify Template](./Minify-Template),
and how to use [Preload](./Preload) to preload templates.