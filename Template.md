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

---

Next, see how to [Minify Template](https://github.com/acoshift/hime/wiki/Minify-Template),
and how to use [Component](https://github.com/acoshift/hime/wiki/Component).