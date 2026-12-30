# Home SOC lab: Wazuh and TheHive on Kali Linux

A small security operations centre on one virtual machine: one tool to spot trouble, another to work the case. Built in May 2025.

![TheHive's login page running in the lab](images/thehive-login.png)

## How the pieces fit

```mermaid
flowchart LR
    W[Wazuh<br/>detects] -. next step .-> T[TheHive<br/>manages cases]
    T --> C[(Cassandra<br/>stores case data)]
    T --> E[(Elasticsearch<br/>makes it searchable)]
```

| Part | Job | Status |
|---|---|---|
| Wazuh 4.11.2 | Collects events and raises alerts | Dashboard running |
| TheHive 5.4.10 | Turns alerts into cases | Running on port 9000 |
| Cassandra 4.1.0 | Stores TheHive's data | Running on port 9042 |
| Elasticsearch | Powers TheHive's search | Running on port 9200 |
| Wazuh to TheHive link | Opens cases from alerts | Not documented yet |
| Attack simulations | Brute force, port scan, ARP spoofing | Not documented yet |

## A problem worth sharing

Cassandra was running, but `cqlsh` failed with "connection refused". The service was listening on the VM's network address, while `cqlsh` tries `127.0.0.1` by default. Naming the address fixed it:

```bash
cqlsh 10.0.2.15 9042
```

![The failed connection to 127.0.0.1, then the working one to 10.0.2.15](images/cassandra-connection.png)

The takeaway: "running" and "reachable" are different questions. Check which address a service is bound to before reinstalling it.

## Evidence

<details>
<summary>Cassandra running</summary>

![systemctl showing Cassandra active](images/cassandra-running.png)
</details>

<details>
<summary>Elasticsearch running</summary>

![systemctl showing Elasticsearch active](images/elasticsearch-running.png)
</details>

<details>
<summary>Wazuh dashboard, behind the Cassandra install</summary>

![Wazuh dashboard open in the browser during setup](images/wazuh-dashboard.png)
</details>

## Rebuilding it

[`scripts/install_elasticsearch.sh`](scripts/install_elasticsearch.sh) installs Elasticsearch 7. For the rest, follow the official guides for [Wazuh](https://documentation.wazuh.com/current/quickstart.html) and [TheHive](https://docs.strangebee.com/).

By [Inalegwu Samuel](https://github.com/CySam001)
