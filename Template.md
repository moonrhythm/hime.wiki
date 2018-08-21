Hime have built-in `html/template` loader and renderer.

```go
package main

import (
	"log"

	"github.com/acoshift/hime"
)

func main() {
	app := hime.New()

	app.Template().
		Parse("index", `<h1>Hello, {{.Name}}</h1>`)

	err := app.
		Handler(hime.Handler(index)).
		Address(":8080").
		ListenAndServe()
	if err != nil {
		log.Fatal(err)
	}
}

func index(ctx *hime.Context) error {
	return ctx.View("index", map[string]interface{}{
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

	"github.com/acoshift/hime"
)

func main() {
	app := hime.New()

	app.Template().
		Dir("template").
		ParseFiles("index", "index.tmpl")

	err := app.
		Handler(hime.Handler(index)).
		Address(":8080").
		ListenAndServe()
	if err != nil {
		log.Fatal(err)
	}
}

func index(ctx *hime.Context) error {
	return ctx.View("index", map[string]interface{}{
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
app.Template().
	Dir("template").
	Root("root").
	ParseFiles("index", "index.tmpl", "layout.tmpl")
```

Use `template.Root` to lookup template when parsing.

Output

```html

<!doctype html>
<title>Hime Example</title>
<div id="app">
	
<h1>Hello, Hime</h1>

</div>

```

---

Next, see how to [Minify Template](https://github.com/acoshift/hime/wiki/Minify-Template),
and how to use [Component](https://github.com/acoshift/hime/wiki/Component).