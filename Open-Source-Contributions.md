# go-lang

**Features**
* [unix: Use extended tcp_info on Linux](https://go-review.googlesource.com/c/sys/+/471275) - Will Hawkins (University of Cincinnati)
* [net/http: support streaming POST content in wasm](https://go-review.googlesource.com/c/go/+/458395) - Will Hawkins (University of Cincinnati)

**Major fixes**

* [x/net/http2: Fix Silly Window Syndrome in Server](https://go-review.googlesource.com/c/net/+/426414) - Will Hawkins (University of Cincinnati)

**Minor fixes**

* [sync/atomic: clarify that 8-byte alignment of variables is due to escape](https://go-review.googlesource.com/c/go/+/410102) - Will Hawkins (University of Cincinnati)
* [unix: add support for TCP_CONNECTION_INFO on macOS](https://go-review.googlesource.com/c/sys/+/411734) - Will Hawkins (University of Cincinnati)
* [net/http, crypto/tls: centralize mgmt of TLS trace events](https://go-review.googlesource.com/c/go/+/403077) - Will Hawkins (University of Cincinnati)
* [unix: define extended TCPInfo on Linux](https://go.googlesource.com/sys/+/6f250766ac09a3fb1fff425169aa045caa4bbbf1) - Will Hawkins (University of Cincinnati)
* [runtime: filter i/o async entries using completion key on windows](https://go-review.googlesource.com/c/go/+/482495) - Will Hawkins (University of Cincinnati)

# Apache Traffic Server

**Improving Responsiveness**

* [Add http2.default_buffer_water_mark config to tune latency](https://github.com/apache/trafficserver/pull/8747) - Randall Meyer (Apple)
* [Add support for TCP_NOTSENT_LOWAT sockopt](https://github.com/apache/trafficserver/pull/8354) - Randall Meyer (Apple)

**Minor fixes**

* [Expose setting some HTTP/2 tunables via sni.yaml](https://github.com/apache/trafficserver/pull/8818)

# goresponsiveness

Stand-alone implementation of "Responsiveness under working conditions" at https://github.com/network-quality/goresponsiveness.

# Responsiveness servers

Stand-alone configuration files to enable "Responsiveness measurement endpoints" at https://github.com/network-quality/server.
