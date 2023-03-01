Our weekly meeting happens on Wednesdays, 8:30am (Pacific Time).

Subscribe to our Google Calendar to be up-to-date [here](https://calendar.google.com/calendar/ical/8501b21c2e1f21fee7f441289b0217f6974c9047496427f66ae1692fa3b59bfc%40group.calendar.google.com/private-dd8c3ba31928d0e1482884748c828b7c/basic.ics).

We host our meetings on Zoom at https://zoom.us/j/93376746932.

### Next Meeting: Februar 28 2023, 8:30am

* iperf2
  - status of wiki documentation
* librespeed update
* OpenWRT
  - status on package hosting
* goresponsiveness

### February 22 2023, 8:30am

* iperf2
  - 2.1.9 rc. Working load, responsiveness with bounce-back.
  - WFA (WiFi Alliance)
  - iperf 2.1.9 will be in perfSonar
  - measuring on load-generating connections works only with the sync'ed clocks to get one-way latency. Clock-sync is assumed to be micro-seconds granularity.
  - @Bob to give links for https://github.com/network-quality/community/wiki/Open-Source-Contributions.
  - @Bob to document responsiveness/latency/... measuring features in a subpage of https://github.com/network-quality/community/wiki.
* librespeed
  - Hosted now at https://speedtest.rysingan.dev
  - Using wildcard URL to force a new TCP connection.
  - Need to finish visualization
* Felix Gaudin
  - Developing another tool to measure networks (including latency), using QUIC.
* OpenWRT
  - Packages for iperf ready. @Bob to check if packages can be hosted on SF.
  - Packages for goresponsiveness awaiting Randall's patches. Once done, will be hosted on github.
* goresponsiveness
  - Randall's changes about to get merged. (https://github.com/network-quality/goresponsiveness/pull/44)
  - MS Windows implementation of "extended stats" is buggy.
* golang
  - https://go-review.googlesource.com/c/go/+/458395 - support streaming POST in WASM, will allow to stream uploads using WASM-generated code.

### February 14 2023, 8:30am

* iperf2 release candidate
  - bounce-back feature added (X every interval)
    - latency measuring probes are on separate connections
  - Tim reported issues with bounceback reporting 0 RPS (on CentOS 7)
  - also issue around compiling on macOS with a missing header file
  - one-way latency: Already exists in iperf2
  - may list iperf2-info at https://github.com/network-quality/community/wiki/Open-Source-Contributions
* draft-teigen-ippm-app-quality-metric-reqs
  - Bob: Composability may be a challenge. Within forwarding plane there can be many logic paths.
  - Bjorn: If you are not measuring everything that is happening, composability is lost.
  - Goal of the draft is to have a metric that is well-suited to monitor network that has "real" traffic.
  - mechanism is missing - will be added
  - New version will come before Yokohama. Comments are welcome.
* librespeed
  - No updates.
* goresponsiveness
  - Merged rev3 into main.
  - Adding traceroute option.
    - Goal:
      - IP-traceroute to find intermediate IP-addresses.
      - Based on IP-address resolve RPM endpoints (if existing).
      - Then, connect to .well-known to measure.
      - test_endpoint from json will allow to know whether or not we are actually hitting the traceroute'd IP-address.
* OpenWRT
  - Fighting openwrt build weirdness for goresponsiveness
  - attempted iperf2.1.9 openwrt package. Same header-file issue as Tim. @Bob to check on this.
  - Next openwrt package will be responsiveness server-side.
* William update on students
  - building crowd-sourced repository for RPM measurements.
  - similar to "downdetector", where people can report their RPM at a specific point-in-time

### February 8 2023, 8:30am

**Agenda:**
* Introductions
  - Peter Heinzmann: Speedtest benchmarking for Swiss operators.
  - Shotah: System's engineer at Eero. Worked with SamKnows.
* Update to wiki/...
* librespeed by Felix Gaudin
  - Load-generation completed. Results look good.
  - work on ping-requests on separate connections
  - ping-requests on load-generating connections. Should check with Cloudflare,... on how they force on load-generating connections.
  - test against default librespeed servers
* OpenWRT by Will Hawkins
  - manpage ready
  - openwrt package now needs to get submitted to upstream.
  - blocked on rev3 into goresponsivenss. rev3 not blocked on IETF-draft.
  - Will to sub
* Discuss draft-teigen-ippm-app-quality-metric-reqs by Bjorn Ivar Teigen
  - Bob: Is it server-to-server? It is client-to-server and also trying to capture the different hops in-between
  - Goal: RPM-community to provide feedback and discuss it. Draft is relevant for RPM to diagnose issues (step-by-step) to identify problem-points. Composable metrics allow to do this.