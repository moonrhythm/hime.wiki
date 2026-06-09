When some templates have to be used for multiple views, preload can be used in this case.

For example

```go
t := app.Template()
t.ParseFiles("index", "index.tmpl", "layout.tmpl", "footer.tmpl")
t.ParseFiles("about-us", "about-us.tmpl", "layout.tmpl", "footer.tmpl")
```

Can rewrite to use preload

```go
t := app.Template()
t.Preload("layout.tmpl", "footer.tmpl")
t.ParseFiles("index", "index.tmpl")
t.ParseFiles("about-us", "about-us.tmpl")
```

---

Next, see how to [Config](./file-config) hime from file.

And see how to load html/template into template using [Component](./component)
