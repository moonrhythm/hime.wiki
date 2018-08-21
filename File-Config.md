Hime can read config from YAML/JSON file.

Sometime frontend developer don't want to write Go 🤯

They can write YAML/JSON instead 😬

For example

```yaml
# config.yaml
server:
  addr: :8080
  gracefulShutdown:
    wait: 5s
    timeout: 10s
routes:
  home: /
  about-us: /about-us
  auth.sign-in: /auth/sign-in
  auth.signout: /auth/signout
  admin.dashboard: /admin/dashboard
  admin.users: /admin/users
globals:
  base_url: http://localhost:8080
  app_name: Hime Example
templates:
- dir: template/web
  root: root
  minify: true
  components:
  - layout.tmpl
  - components/footer.tmpl
  list:
    web.home:
    - home.tmpl
    web.auth/sign-in:
    - auth/sign-in.tmpl
    - auth/layout.tmpl
- dir: template/admin
  root: root
  minify: true
  components:
  - layout.tmpl
  list:
    admin.dashboard:
    - dashboard.tmpl
    admin.users:
    - users.tmpl
```

```go
app.ParseConfigFile("config.yaml")
```

## Split multiple files

When parsing config, hime won't remove old config,
but will add or override if new config contain that field.

```yaml
# server.yaml
server:
  addr: :8080
  gracefulShutdown:
    wait: 5s
    timeout: 10s
```

```yaml
routes:
  home: /
  about-us: /about-us
  auth.sign-in: /auth/sign-in
  auth.signout: /auth/signout
  admin.dashboard: /admin/dashboard
  admin.users: /admin/users
```

```go
app.ParseConfigFile("server.yaml")
app.ParseConfigFile("routes.yaml")
```

## Separate template config

```yaml
# web.yaml
dir: template/web
root: root
minify: true
components:
- layout.tmpl
- components/footer.tmpl
list:
  web.home:
  - home.tmpl
  web.auth/sign-in:
  - auth/sign-in.tmpl
  - auth/layout.tmpl
```

```yaml
# admin.yaml
dir: template/admin
root: root
minify: true
components:
- layout.tmpl
list:
  admin.dashboard:
  - dashboard.tmpl
  admin.users:
  - users.tmpl
```

```go
app.Template().ParseConfigFile("web.yaml")
app.Template().ParseConfigFile("admin.yaml")
```

---

Next, see how to [Graceful Shutdown](./graceful-shutdown) server.