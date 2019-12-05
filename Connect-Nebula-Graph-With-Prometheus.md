# Nebula Graph With Prometheus

## Introduction to Prometheus

Prometheus is an open-source system monitoring and alerting toolkit originally built at SoundCloud. Since its inception in 2012, many companies and organizations have adopted Prometheus, and the project has a very active developer and user community. It is now a standalone open source project and maintained independently of any company. To emphasize this, and to clarify the project's governance structure, Prometheus joined the Cloud Native Computing Foundation in 2016 as the second hosted project, after Kubernetes.

Prometheus's main features are:

- a multi-dimensional data model with time series data identified by metric name and key/value pairs
- PromQL, a flexible query language to leverage this dimensionality
- no reliance on distributed storage; single server nodes are autonomous
- time series collection happens via a pull model over HTTP
- pushing time series is supported via an intermediary gateway
- targets are discovered via service discovery or static configuration
- multiple modes of graphing and dashboarding support

## Connect Nebula Graph With Prometheus

### Installing Prometheus

For details on quick start of Prometheus, please refer to the official documentation https://prometheus.io/docs/prometheus/latest/getting_started/ or follow the instructions.

#### Downloading the Latest Release

Download the latest release of Prometheus for your platform, then extract it:

```bash
tar xvfz prometheus-*.tar.gz
cd prometheus-*
```

#### Configuring Prometheus

We've stripped out most of the comments in the example file to make it more succinct (comments are the lines prefixed with a #).

```yaml
global:
  scrape_interval:     15s # Controls how often Prometheus will scrape targets. By default, scrape targets every 15 seconds.

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  # Add the following labels for each metrics or alerts. This is only valid when outputting to the external system.
  # For example: external storage, sending warnings, etc.
  external_labels:
    monitor: 'codelab-monitor'

# Data crawling configurations, mainly used to configure data crawling tasks (crawling cycle, crawling endpoint, crawling URL, etc.)
scrape_configs:   # Controls what resources Prometheus monitors
  # The job name is added as a label `job=<job_name>` to any time series scraped from this config.
  # Data crawling task names
  - job_name: 'prometheus'

    # Override the global default and scrape targets from this job every 5 seconds.
    scrape_interval: 5s
  
    static_configs:
      # 爬取目标，['host:port']，默认url是`/metrics`
      # Crawling targets, ['host:port'], the default url is `/metrics`
      - targets: ['localhost:9090']
```

### Connect Nebula Graph With Prometheus

Prometheus supports fetching metrics with `push/pull`. **Nebula Graph** only supports `pull`. When you pull, Prometheus pulls metrics data periodically from certain endpoints via HTTP requests.

### Start Nebula Graph

Refer to [Get Started](https://github.com/vesoft-inc/nebula/blob/master/docs/manual-CN/1.overview/2.quick-start/1.get-started.md) to start **Nebula Graph** services.

Run the following command in your terminal to start **Nebula Graph** services.

```bash
$ /usr/local/nebula/scripts/nebula.service start all
```

The following information is returned.

![image.png](https://cdn.nlark.com/yuque/0/2019/png/208152/1575449705781-6529c066-9c84-477f-bcbb-86a4985ecc1f.png#align=left&display=inline&height=372&name=image.png&originHeight=372&originWidth=1581&size=53315&status=done&style=none&width=1581)

Run the following command to check whether the services have been started successfully.

```bash
$ /usr/local/nebula/scripts/nebula.service status all
```

The following information is returned.

![](https://cdn.nlark.com/yuque/0/2019/png/208152/1574393818594-34043c2f-7a4f-47c0-adf6-d2893af9e3d9.png#align=left&display=inline&height=264&originHeight=264&originWidth=1570&size=0&status=done&style=none&width=1570)

### Configure and Start Prometheus

In this section, we only modify the endpoints that pull the metrics data. An example configuration file `prometheus.yml` is as follows.

```yaml
# my global config
global:
  scrape_interval:     15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# Alertmanager configuration
alerting:
  alertmanagers:
  - static_configs:
    - targets:
      # - alertmanager:9093

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any time series scraped from this config.
  - job_name: 'prometheus'

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
    - targets: ['localhost:11000', 'localhost:12000', 'localhost:13000']
```

As shown above, for default configuration **Nebula Graph**, i.e. the single node, we only need to pull data of endpoints 11000, 12000, and 13000. For non-default configuration or clusters, you need to expose all the HTTP endpoints of all services to Prometheus.

### Check Metrics via Prometheus

After executing the above three steps successfully, all the configurations are completed and **Nebula Graph** and Prometheus are connected. Now you can access the graphical operation interface provided by Prometheus through a browser, enter `http: // localhost: 9090` in the browser, then input `add_edges_latency_bucket` in the query box of Prometheus, click the `execute` button to check the value of the corresponding metrics. Consider the following example:
![image](https://user-images.githubusercontent.com/42762957/69702038-465c3200-1129-11ea-8641-2ece295390a1.png)
