When some template have to use for multiple view, preload can be use in this case.

For example

```go
app.Template().
	ParseFiles("index", "index.tmpl", "layout.tmpl", "footer.tmpl").
	ParseFiles("about-us", "about-us.tmpl", "layout.tmpl", "footer.tmpl")
```

Can rewrite to use preload

```go
app.Template().
	Preload("layout.tmpl", "footer.tmpl").
	ParseFiles("index", "index.tmpl").
	ParseFiles("about-us", "about-us.tmpl")
```

---

Next, see how to [Config](./file-config) hime from file.

And see how to load html/template into template using [Component](./component)