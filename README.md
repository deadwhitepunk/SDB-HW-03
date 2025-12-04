# Домашнее задание к занятию «ELK»

### Желонкин Дмитрий

### Задание 1. Elasticsearch 

Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный. 

*Приведите скриншот команды 'curl -X GET 'localhost:9200/_cluster/health?pretty', сделанной на сервере с установленным Elasticsearch. Где будет виден нестандартный cluster_name*.

![Смена Cluster name](https://github.com/deadwhitepunk/sdb-hw-03/blob/main/img/image_elastic_cluster.png)

---

### Задание 2. Kibana

Установите и запустите Kibana.

*Приведите скриншот интерфейса Kibana на странице http://<ip вашего сервера>:5601/app/dev_tools#/console, где будет выполнен запрос GET /_cluster/health?pretty*.

![Команда в kibana cluster](https://github.com/deadwhitepunk/sdb-hw-03/blob/main/img/image_kibana_cluster.png)

---

### Задание 3. Logstash

Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch. 

*Приведите скриншот интерфейса Kibana, на котором видны логи Nginx.*

![Логи nginx в кибана](https://github.com/deadwhitepunk/sdb-hw-03/blob/main/img/image_kibana_logs_nginx.png)

---

### Задание 4. Filebeat. 

Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat. 

*Приведите скриншот интерфейса Kibana, на котором видны логи Nginx, которые были отправлены через Filebeat.*

![Логи nginx в кибана](https://github.com/deadwhitepunk/sdb-hw-03/blob/main/img/image_kibana_filebeats.png)

## Дополнительные задания (со звёздочкой*)
Эти задания дополнительные, то есть не обязательные к выполнению, и никак не повлияют на получение вами зачёта по этому домашнему заданию. Вы можете их выполнить, если хотите глубже шире разобраться в материале.

### Задание 5*. Доставка данных 

Настройте поставку лога в Elasticsearch через Logstash и Filebeat любого другого сервиса , но не Nginx. 
Для этого лог должен писаться на файловую систему, Logstash должен корректно его распарсить и разложить на поля. 

Будем парсить лог службы dpkg (/var/log/dpkg.log)
В нем содержатся логи установки пакетов. Для тестирования установим zabbix-agent. 
Поля события установки zabbix-agent:

![Логи nginx в кибана filebeat](https://github.com/deadwhitepunk/sdb-hw-03/blob/main/img/image_kibana_dpkg.png)
![Логи nginx в кибана сортировка filebeat](https://github.com/deadwhitepunk/sdb-hw-03/blob/main/img/image_kibana_dpkg_search_zabbix.png)

```json
{
  "@timestamp": [
    "2025-12-03T11:54:42.352Z"
  ],
  "@version": [
    "1"
  ],
  "@version.keyword": [
    "1"
  ],
  "agent.ephemeral_id": [
    "903d36d8-a01e-4abd-bbb5-9d0264b27eb8"
  ],
  "agent.ephemeral_id.keyword": [
    "903d36d8-a01e-4abd-bbb5-9d0264b27eb8"
  ],
  "agent.id": [
    "0e1a9c99-b8ae-4d46-8e0e-a931ee53745b"
  ],
  "agent.id.keyword": [
    "0e1a9c99-b8ae-4d46-8e0e-a931ee53745b"
  ],
  "agent.name": [
    "6ea2e7d568c2"
  ],
  "agent.name.keyword": [
    "6ea2e7d568c2"
  ],
  "agent.type": [
    "filebeat"
  ],
  "agent.type.keyword": [
    "filebeat"
  ],
  "agent.version": [
    "8.14.3"
  ],
  "agent.version.keyword": [
    "8.14.3"
  ],
  "ecs.version": [
    "8.0.0"
  ],
  "ecs.version.keyword": [
    "8.0.0"
  ],
  "event.original": [
    "2025-12-03 11:54:40 status installed zabbix-agent:amd64 1:6.0.14+dfsg-1+b1"
  ],
  "event.original.keyword": [
    "2025-12-03 11:54:40 status installed zabbix-agent:amd64 1:6.0.14+dfsg-1+b1"
  ],
  "fields.service": [
    "dpkg"
  ],
  "fields.service.keyword": [
    "dpkg"
  ],
  "host.name": [
    "6ea2e7d568c2"
  ],
  "host.name.keyword": [
    "6ea2e7d568c2"
  ],
  "input.type": [
    "log"
  ],
  "input.type.keyword": [
    "log"
  ],
  "log.file.path": [
    "/var/log/dpkg.log"
  ],
  "log.file.path.keyword": [
    "/var/log/dpkg.log"
  ],
  "log.offset": [
    14088
  ],
  "message": [
    "2025-12-03 11:54:40 status installed zabbix-agent:amd64 1:6.0.14+dfsg-1+b1"
  ],
  "message.keyword": [
    "2025-12-03 11:54:40 status installed zabbix-agent:amd64 1:6.0.14+dfsg-1+b1"
  ],
  "pkg.arch": [
    "amd64"
  ],
  "pkg.arch.keyword": [
    "amd64"
  ],
  "pkg.name": [
    "zabbix-agent"
  ],
  "pkg.name.keyword": [
    "zabbix-agent"
  ],
  "pkg.status": [
    "installed"
  ],
  "pkg.status.keyword": [
    "installed"
  ],
  "pkg.timestamp": [
    "2025-12-03 11:54:40"
  ],
  "pkg.timestamp.keyword": [
    "2025-12-03 11:54:40"
  ],
  "pkg.version": [
    "1:6.0.14+dfsg-1+b1"
  ],
  "pkg.version.keyword": [
    "1:6.0.14+dfsg-1+b1"
  ],
  "tags": [
    "beats_input_codec_plain_applied"
  ],
  "tags.keyword": [
    "beats_input_codec_plain_applied"
  ],
  "_id": "xb8Q5JoBaBjcL_wkpzn3",
  "_index": "logs_dpkg_gen%-2025.12.03",
  "_score": null
}
```



*Приведите скриншот интерфейса Kibana, на котором будет виден этот лог и напишите лог какого приложения отправляется.*

Конфиги:
pipelines.yml
```yaml
- pipeline.id: service_stamped_dpkg_logs
  pipeline.workers: 1
  pipeline.batch.size: 1
  path.config: "/usr/share/logstash/config/pipelines/dpkg.conf"
```
nginx.conf
```conf
input {
  beats {
        port => 5044
  }
}

filter {
        grok {
                match => { "message" => "%{IPORHOST:remote_ip} - %{DATA:user_name}
\[%{HTTPDATE:access_time}\] \"%{WORD:http_method} %{DATA:url} HTTP/%{NUMBER:http_version}\"
%{NUMBER:response_code} %{NUMBER:body_sent_bytes}
\"%{DATA:referrer}\" \"%{DATA:agent}\"" }
        }
        mutate {
                remove_field => [ "host" ]
        }
}

output {
  stdout {
  }
  elasticsearch {
      hosts => [ "${ES_HOST}" ]
      index => "logs_nginx_gen%-%{+YYYY.MM.dd}"
  }
}
```

dpkg.conf
```conf
input {
  beats {
        port => 5044
  }
}

filter {
  grok {
    match => {
      "message" => "%{TIMESTAMP_ISO8601:[pkg][timestamp]} status %{WORD:[pkg][status]} %{DATA:[pkg][name]}:%{WORD:[pkg][arch]} %{GREEDYDATA:[pkg][version]}"
    }
  }
}

output {
  stdout {
  }
  elasticsearch {
      hosts => [ "${ES_HOST}" ]
      index => "logs_dpkg_gen%-%{+YYYY.MM.dd}"
  }

```
filebeat.yml
```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/dpkg.log

    fields:
      service: dpkg

output.logstash:
  enabled: true
  hosts: ["logstash:5044"]
```