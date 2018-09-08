Hime have built-in graceful shutdown logic.

When hime received SIGTERM, `Notify` function will be called.
You can set health check readiness to error on notify.

Hime will wait until `Wait` time has passed before starting shutdown server.
This help load balancer to probe readiness until status change to unready to stop send request to shutdown server.

If server took too long to shutdown, hime will wait until `Timeout` time has passed before force shutdown.

```go
package main

import (
	"log"
	"time"

	"github.com/moonrhythm/hime"
)

func main() {
	app := hime.New()

	app.Handler(hime.Handler(func(ctx *hime.Context) error {
		return ctx.String("ok")
	}))

	app.GracefulShutdown().
		Notify(func() {
			log.Println("receivced shutdown signal")
			log.Println("server will shutdown in 5s")
			log.Println("and wait all requests to finish in 10s before force shutdown")
		}).
		Wait(5 * time.Second).
		Timeout(10 * time.Second)

	err := app.Address(":8080").ListenAndServe()
	if err != nil {
		log.Fatal(err)
	}
}
```