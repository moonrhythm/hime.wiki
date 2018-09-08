Hime can minify HTML, CSS, and JavaScript inside template
using [tdewolff/minify](https://github.com/tdewolff/minify)

```go
package main

import (
	"log"

	"github.com/moonrhythm/hime"
)

func main() {
	app := hime.New()

	app.Template().
		Minify().
		Parse("index", `
			<!doctype html>
			<html>
				<head>
					<title>Hime</title>
					<style>
						h1 {
							color: blue;
						}
					</style>
				</head>
				<body>
					<h1>Hello, {{.Name}}</h1>
					<script>
						alert('Hello, {{.Name}}')
					</script>
				</body>
			</html>
		`)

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

Output

```html
<!doctype html><title>Hime</title><style>h1{color:blue}</style><h1>Hello, Hime</h1><script>alert('Hello, Hime')</script>
```