# HOMER 7

## Overview of Components
There are quite a few components which make up a complete Homer 7 stack.  Below is the list for this guide.

- [HEPlify Capture Agent](https://github.com/sipcapture/heplify)
- [HEPlify Server](https://github.com/sipcapture/heplify-server)
- [PostgreSQL 10+](https://www.postgresql.org/)
- [Homer-app](https://github.com/sipcapture/homer-app)
- [Prometheus](https://prometheus.io/)
- [VictoriaMetrics](https://github.com/VictoriaMetrics)
- [Grafana](https://grafana.com/)
- [Loki and Promtail](https://github.com/grafana/loki)

### Operating System Note
A quick note regarding the other components used in this guide.  My operating system of choice is CentOS 7 for this guide.  As such, I have referenced and used RPM and YUM repos wherever possible to make updating components easier in the future.  This should work fine for most RedHat distributions.  If you prefer to use a different Linux distribution, please adjust accordingly and/or feel free to suggest the required edits so as to make this guide as complete as possible.