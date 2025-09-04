# 🐝 TheHive SOC Platform Installation Guide

## 📦 Main Components

1. 🛠️ System Dependencies → wget, gnupg, curl, git, Python, certificates, etc.
2. ☕ Amazon Corretto JDK 11 → Java runtime for Hive.
3. 🗄️ Apache Cassandra → Distributed NoSQL database.
4. 📊 Elasticsearch → Data indexing & search engine.
5. 🐝 Apache Hive → Data warehouse system.

---

## Step 1 – Install Required Dependencies 🛠️

```bash
apt install wget gnupg apt-transport-https git ca-certificates ca-certificates-java curl software-properties-common python3-pip lsb-release
```

---

## Step 2 – Install Amazon Corretto JDK 11 ☕

```bash
wget -qO- https://apt.corretto.aws/corretto.key | sudo gpg --dearmor -o /usr/share/keyrings/corretto.gpg
echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" | sudo tee -a /etc/apt/sources.list.d/corretto.sources.list
sudo apt update
sudo apt install java-common java-11-amazon-corretto-jdk
echo JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto" | sudo tee -a /etc/environment
export JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto"
java -version
```

---

## Step 3 – Add Apache Cassandra GPG Key 🔑

```bash
wget -qO - https://downloads.apache.org/cassandra/KEYS | sudo gpg --dearmor -o /usr/share/keyrings/cassandra-archive.gpg
```

## Step 4 – Add Apache Cassandra Repository 📦

```bash
echo "deb [signed-by=/usr/share/keyrings/cassandra-archive.gpg] https://debian.cassandra.apache.org 41x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
```

## Step 5 – Install Apache Cassandra 🗄️

```bash
sudo apt update
sudo apt install cassandra
cassandra -v
sudo systemctl status cassandra
```

## Step 6 – Install Elasticsearch Dependencies 📊

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
sudo apt-get install apt-transport-https
```

## Step 7 – Add Elasticsearch Repository 📂

```bash
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-7.x.list
```

## Step 8 – Install Elasticsearch 📊

```bash
sudo apt update
sudo apt install elasticsearch
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch
sudo systemctl status elasticsearch
```

## Step 9 – Configure Apache Cassandra ⚙️

```bash
cd /etc/cassandra/
sudo nano cassandra.yaml
```

- Set `cluster_name: 'TheHiveCluster'`
- Set `listen_address` and `rpc_address` to node IP
- Configure `seed_provider` with seed node IP

```bash
sudo systemctl restart cassandra
```

## Step 10 – Reset Cassandra Data & Restart Service 🔄

```bash
sudo systemctl stop cassandra
sudo rm -rf /var/lib/cassandra/*
sudo systemctl start cassandra
sudo systemctl status cassandra
```

## Step 11 – Configure Elasticsearch ⚙️

```bash
cd /etc/elasticsearch/
sudo nano elasticsearch.yml
```

- Set `cluster.name: thehive`
- Set `node.name: node-1`
- Set `network.host: 0.0.0.0`
- Set `http.port: 9200`
- Uncomment and edit `cluster.initial_master_nodes: ["node-1"]`

```bash
sudo systemctl restart elasticsearch
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch
sudo systemctl status elasticsearch
```

## Step 12 – Configure File Storage for TheHive 🗂️

```bash
sudo mkdir -p /opt/thp/thehive/files
sudo useradd --system --create-home --shell /bin/false thehive
sudo groupadd thehive
sudo chown -R thehive:thehive /opt/thp/thehive/files
```

## Step 13 – Download & Install TheHive `.deb` Package 📦

```bash
wget -O /tmp/thehive_5.5.7-1_all.deb https://thehive.download.strangebee.com/5.5/deb/thehive_5.5.7-1_all.deb
wget -O /tmp/thehive_5.5.7-1_all.deb.sha256 https://thehive.download.strangebee.com/5.5/sha256/thehive_5.5.7-1_all.deb.sha256
wget -O /tmp/thehive_5.5.7-1_all.deb.asc https://thehive.download.strangebee.com/5.5/asc/thehive_5.5.7-1_all.deb.asc
cd /tmp
sha256sum -c thehive_5.5.7-1_all.deb.sha256
curl -o /tmp/strangebee.gpg https://keys.download.strangebee.com/latest/gpg/strangebee.gpg
gpg --import /tmp/strangebee.gpg
gpg --verify /tmp/thehive_5.5.7-1_all.deb.asc /tmp/thehive_5.5.7-1_all.deb
sudo dpkg -i /tmp/thehive_5.5.7-1_all.deb
sudo apt --fix-broken install
sudo systemctl enable thehive
sudo systemctl start thehive
sudo systemctl status thehive
```

## Step 14 – Edit TheHive Configuration (`application.conf`) ⚙️

```bash
sudo nano /etc/thehive/application.conf
```

Update:

```hocon
cluster.name = "thehive-cluster"
cluster.host = "192.168.1.100"
application.baseUrl = "http://192.168.1.100:9000"
search {
  index-name = thehive
  uri = "http://127.0.0.1:9200"
}
cassandra {
  cluster-name = thehive
  hosts = ["127.0.0.1"]
}
storage {
  provider = localfs
  localfs.location = /opt/thp/thehive/files
}
```

Restart and check service:

```bash
sudo systemctl restart thehive
sudo systemctl status thehive
sudo systemctl status cassandra
sudo systemctl status elasticsearch
```

## Step 15 – Access TheHive Web UI 🌐

- Open a browser and go to:

```
http://192.168.1.100:9000
```

- The **TheHive login page** should appear, confirming all services are running and connected.
- Optional: Verify firewall allows port 9000 if login page does not load.

---

*Document created by ANITH C.*

