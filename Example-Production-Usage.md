Creating a zookeeper connection suitable for use in a long-running production environment is slightly more involved than a trivial example.

```go
// Create a simple wrapper to route internal log messages to a suitable logger rather than simply the console.
// zkGlogger send messages to the github.com/golang/glog package.

type zkGlogger struct{}

func (*zkGlogger) Printf(_fmt string, args ...interface{}) {
  glog.InfoDepth(1, fmt.Sprintf(_fmt, args...))
}

// 5 is generally the minimum for a quorum that provides high availability.
addrs := []string{"zk-host-1", "zk-host-2", "zk-host-3", "zk-host-4", "zk-host-5",}

conn, _, err := zk.Connect(addrs, time.Second,
  // CloseOnSessionExpiration is really the only safe behavior for complex clients.
  // If the session expires, watchers are completely invalid.
  // At this point, an application must rebuild the world from scratch to be safe.
  zk.CloseOnSessionExpiration(true),
  // Zookeeper server addresses can change, so allow their DNS name to be resolved
  // as necessary. The default implementation caches resolved addresses forever to match
  // the Java client behavior, but is not generally useful.
  zk.WithHostProvider(&zk.SimpleDNSHostProvider{}),
  // Most applications have a unified log. Zookeeper client messages are useful during
  // debugging and worth routing to the unified log.
  zk.WithLogger(&zkGlogger),
  // DynamicReconfig makes quorum maintenance safer and reduces (but does not eliminate)
  // the need to actively redistribute the bootstrap configuration used by client.
  zk.WithDynamicReconfig(),
)

// In all likelihood an error during Connect() is a fatal error for the application.
// It means that the application will never be able to connect to the quorum. Connect is
// actually more like "keep trying to connect forever, or until explicitly closed."
if err != nil {
  panic(err)
}

_, stat, err := conn.Exists("/")
if err != nil {
  fmt.Println("error:", err)
} else {
  fmt.Printf("stat /: %+v\n", stat)
}
```