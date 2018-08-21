Welcome to the Hime wiki!

Hime is a "bring your own handler" Go web framework.

Aim to increase productivity for developing MPA (Multiple-Page Application website).

### Core focus

- Add standard to code
- Compatible with net/http compatible router
- Compatible with http.Handler
- Compatible with net/http middlewares
- Use standard html/template for views
- Built-in core functions for build web server
- Reduce developer bugs

Hime **DO NOT** aim to be the fastest web framework.

See [Getting-Started](https://github.com/acoshift/hime/wiki/Getting-Started) for start using Hime

## Example

```go
func main() {
    app := hime.New()

    app.Template().
        ParseFiles("index", "index.tmpl", "_layout.tmpl").
        Minify()

    app.GracefulShutdown()

    app.
        Routes(hime.Routes{
            "index": "/",
        }).
        Handler(router()).
        Address(":8080").
        ListenAndServe()
}

func router() http.Handler {
    mux := http.NewServeMux()
    mux.Handle("/", hime.Handler(indexHandler))
    return middleware.Chain(
        logRequestMethod,
        logRequestURI,
    )(mux)
}

func logRequestURI(h http.Handler) http.Handler {
    return hime.Handler(func(ctx *hime.Context) error {
        log.Println(ctx.RequestURI)
        return h
    })
}

func logRequestMethod(h http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        log.Println(r.Method)
        h.ServeHTTP(w, r)
    })
}

func indexHandler(ctx *hime.Context) error {
    if ctx.URL.Path != "/" {
        return ctx.RedirectTo("index")
    }
    return ctx.View("index", map[string]interface{}{
        "Name": "Acoshift",
    })
}
```

### More Examples

- [Todo App](https://github.com/acoshift/todo-hime)

## Compatibility with net/http

### Handler

Hime doesn't have built-in router, you can use any http.Handler.

`hime.Handler` already implements `http.Handler`, so you can use hime's handler anywhere in your router that support http.Handler.

### Middleware

Hime use native func(http.Handler) http.Handler for middleware.
You can use any middleware that compatible with this type.

```go
func logRequestMethod(h http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        log.Println(r.Method)
        h.ServeHTTP(w, r)
    })
}
```

You can also use hime's handler with middleware

```go
func logRequestURI(h http.Handler) http.Handler {
    return hime.Handler(func(ctx *hime.Context) error {
        log.Println(ctx.RequestURI)
        return ctx.Handle(h)
    })
}
```

Inject data to context

```go
func injectData(h http.Handler) http.Handler {
    return hime.Handler(func(ctx *hime.Context) error {
        ctx.WithValue(ctxKeyData{}, "injected data!")
        return ctx.Handle(h)
    })
}
```

Retrieve data from context like context.Context

```go
ctx.Value(ctxKeyData{}).(string)
```

### Use hime.App as Handler

If you don't want to use hime's built-in graceful shutdown,
you can use hime.App as normal handler.

```go
func main() {
    app := hime.New()

    app.Template().
        ParseFiles("index", "index.tmpl", "_layout.tmpl").
        Minify()

    app.
        Routes(hime.Routes{
            "index": "/",
        }).
        Handler(router())

    http.ListenAndServe(":8080", app)
}
```

## Panic when return error

When return error from handler, hime will panic,
this mean you should handle error and only return unrecovery error.

```go
func signInHandler(ctx *hime.Context) error {
    username := r.FormValue("username")

    user, err := findUser(username)
    if err == ErrUserNotFound {
        return ctx.Status(http.StatusBadRequest).Error("invalid username")
    }
    if err != nil {
        return err // database connection error ?
    }
    ...
}
```

## Why some functions use panic

Hime try to reduce developer errors, some error can detect while development.
Hime will panic for that type of errors.