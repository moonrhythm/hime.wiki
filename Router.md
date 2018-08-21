Hime doesn't have built-in router, you can use any net/http compatible router with hime.

## Using net/http ServeMux

```go
package main

import (
	"log"
	"net/http"

	"github.com/acoshift/hime"
)

func main() {
	mux := http.NewServeMux()
	mux.Handle("/", hime.Handler(index))
	mux.Handle("/hello/", http.StripPrefix("/hello", hime.Handler(hello)))

	err := hime.New().
		Handler(mux).
		Address(":8080").
		ListenAndServe()
	if err != nil {
		log.Fatal(err)
	}
}

func index(ctx *hime.Context) error {
	return ctx.String("Hello, Hime!!!")
}

func hello(ctx *hime.Context) error {
	return ctx.String("Hello, %s", ctx.URL.Path[1:])
}
```

## Using [gorilla/mux](http://github.com/gorilla/mux)

```go
package main

import (
	"log"

	"github.com/acoshift/hime"
	"github.com/gorilla/mux"
)

func main() {
	r := mux.NewRouter()
	r.Handle("/", hime.Handler(index))
	r.Handle("/hello/{name}", hime.Handler(hello))

	err := hime.New().
		Handler(r).
		Address(":8080").
		ListenAndServe()
	if err != nil {
		log.Fatal(err)
	}
}

func index(ctx *hime.Context) error {
	return ctx.String("Hello, Hime!!!")
}

func hello(ctx *hime.Context) error {
	name := mux.Vars(ctx.Request)["name"]
	return ctx.String("Hello, %s", name)
}
```

## Using [julienschmidt/httprouter](https://github.com/julienschmidt/httprouter)

```go
package main

import (
	"log"
	"net/http"

	"github.com/acoshift/hime"
	"github.com/julienschmidt/httprouter"
)

func main() {
	r := httprouter.New()
	r.Handler(http.MethodGet, "/", hime.Handler(index))
	r.Handler(http.MethodGet, "/hello/:name", hime.Handler(hello))

	err := hime.New().
		Handler(r).
		Address(":8080").
		ListenAndServe()
	if err != nil {
		log.Fatal(err)
	}
}

func index(ctx *hime.Context) error {
	return ctx.String("Hello, Hime!!!")
}

func hello(ctx *hime.Context) error {
	name := httprouter.ParamsFromContext(ctx).ByName("name")
	return ctx.String("Hello, %s", name)
}
```

---

Next, see how to load [Template](https://github.com/acoshift/hime/wiki/Template)