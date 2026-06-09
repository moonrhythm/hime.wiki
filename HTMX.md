hime ships small helpers for [htmx](https://htmx.org), so you can drive partial
page updates while staying in Go's `html/template`. They are thin wrappers over
the `HX-*` headers — no client runtime beyond htmx itself.

## Detect htmx requests

`ctx.IsHTMX()` reports whether the request came from htmx (the `HX-Request`
header). Use it to return a partial for htmx and a full page otherwise.

```go
func list(ctx *hime.Context) error {
	items := loadItems()
	if ctx.IsHTMX() {
		return ctx.Component("item-list", items)
	}
	return ctx.View("items-page", items)
}
```

## Redirect and refresh

htmx does not follow normal `3xx` redirects, so use `ctx.HTMXRedirect` to
redirect the browser from an htmx response. Params are applied like
`ctx.Redirect`.

```go
func create(ctx *hime.Context) error {
	// ... create the item ...
	return ctx.HTMXRedirect("/items")
}
```

`ctx.HTMXRefresh()` tells htmx to do a full page reload.

## Swap and target

Override how and where htmx swaps the response. These are chainable and compose
with the render methods.

```go
func delete(ctx *hime.Context) error {
	// ... delete the item ...
	return ctx.HTMXRetarget("#list").HTMXReswap("outerHTML").Component("list", items)
}
```

## Trigger client events

`ctx.HTMXTrigger` fires client-side events via the `HX-Trigger` header. With no
detail it sends the bare event name; with a detail value it sends
`{event: detail}` as JSON.

```go
ctx.HTMXTrigger("itemAdded")                          // HX-Trigger: itemAdded
ctx.HTMXTrigger("itemAdded", map[string]any{"id": 7}) // HX-Trigger: {"itemAdded":{"id":7}}
```

## Out-of-band swaps

Render components to strings to build a response from several fragments (for
`hx-swap-oob`). See [Component](./Component).

```go
func update(ctx *hime.Context) error {
	row, err := ctx.RenderComponentToString("row", item)
	if err != nil {
		return err
	}
	badge, err := ctx.RenderComponentToString("cart-badge", cart)
	if err != nil {
		return err
	}
	return ctx.HTML(row + badge)
}
```
