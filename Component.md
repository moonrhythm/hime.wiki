When some template have to use for multiple view, component can be use in this case.

For example

```go
app.Template().
	ParseFiles("index", "index.tmpl", "layout.tmpl", "footer.tmpl").
	ParseFiles("about-us", "about-us.tmpl", "layout.tmpl", "footer.tmpl")
```

Can rewrite to use component

```go
app.Template().
	Component("layout.tmpl", "footer.tmpl").
	ParseFiles("index", "index.tmpl").
	ParseFiles("about-us", "about-us.tmpl")
```

---

Next, see how to use [Config](file-config) hime from file.