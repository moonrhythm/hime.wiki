# Auto generate self-signed certificate

Hime can help to auto generate self-signed certificate for running https web server while development.

For example, to start https web server on port 8080

```go
package main

import (
	"log"
	"net/http"

	"github.com/acoshift/hime"
)

func main() {
	app := hime.New()
	app.Handler(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte("ok"))
	}))

	app.Address(":8080")
	app.SelfSign(hime.SelfSign{})

	log.Fatal(app.ListenAndServe())
}
```