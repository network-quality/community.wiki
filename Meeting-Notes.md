Our weekly meeting happens on Wednesdays, 8:30am (Pacific Time).

Subscribe to our Google Calendar to be up-to-date [here](https://calendar.google.com/calendar/ical/8501b21c2e1f21fee7f441289b0217f6974c9047496427f66ae1692fa3b59bfc%40group.calendar.google.com/private-dd8c3ba31928d0e1482884748c828b7c/basic.ics).

We host our meetings on Zoom at https://zoom.us/j/93376746932.

### Next Meeting: February 14 2023, 8:30am

* librespeed
* OpenWRT
* iperf2 release candidate
* draft-teigen-ippm-app-quality-metric-reqs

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