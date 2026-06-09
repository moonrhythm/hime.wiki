`hime.Context` embeds `*http.Request`, so every standard request method is
available. On top of that it adds typed value helpers that trim surrounding
spaces (and strip `,` thousands separators) before parsing.

## Form, post-form and query values

Three parallel families read values:

- `FormValue*` — query string **and** request body (same source as `http.Request.FormValue`)
- `PostFormValue*` — request body only
- `QueryValue*` — query string only

```go
page := ctx.QueryValueInt("page")          // /list?page=2  ->  2
name := ctx.PostFormValueTrimSpace("name") // trims surrounding spaces
qty  := ctx.FormValueInt("qty")            // "1,234"  ->  1234
```

Each family provides `TrimSpace`, `TrimSpaceComma`, `Int`, `Int64`, `Float32`,
and `Float64`.

## Multiple values

For repeated fields (checkboxes, multi-select, repeated query params) use the
slice getters:

```go
tags := ctx.QueryValues("tag")  // /?tag=go&tag=web  ->  [go web]
ids  := ctx.PostFormValues("id")
all  := ctx.FormValues("id")    // query + body
```

## Binding the body

```go
var body struct {
	Name string `json:"name"`
}
err := ctx.BindJSON(&body) // or ctx.BindXML(&body)
```

## File uploads

```go
file, header, err := ctx.FormFileNotEmpty("avatar") // errors on an empty upload
header, err := ctx.FormFileHeader("avatar")          // header without opening the file
```

## Cookies

```go
ctx.AddCookie("session", token, &hime.CookieOptions{
	Path:     "/",
	HttpOnly: true,
	Secure:   true,
	SameSite: http.SameSiteLaxMode,
})

v := ctx.CookieValue("session")
ctx.DelCookie("session", nil)
```
