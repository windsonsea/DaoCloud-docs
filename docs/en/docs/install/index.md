---
MTPE: windsonsea
date: 2026-12-24
---

# Overview

DaoCloud Enterprise (DCE) builds on basic modules such as Container Management, Global Management, and Insight,
and can add modules such as Service Mesh, Microservice Engine, Multicloud Management, Data Middleware, Container Registry,
Cloud Edge Collaboration, and Containerized VM on demand. It has more comprehensive features and better adapts to
various production environment requirements.

## Installation Process

The installation process of DCE is as follows:

```mermaid
flowchart TB

    start([fa:fa-user DCE<br>Installation Process]) -.- arch[Learn Deployment Architecture]
    arch --> deploy[Check Deployment Requirements]
    deploy --> prepare[Prepare Environment]
    prepare --> download[Download Offline Package]
    download --> config[Edit<br>clusterConfig.yaml]
    
    config -.-> other-k8s[Install on<br>Different K8s]
    config -.-> install[Normal Installation]
    config -.-> other-os[Install on<br>Different Linux]

    other-k8s -.-> ocp[Install on<br>OpenShift OCP]
    other-k8s -.-> ali[Install on<br>Alibaba Cloud ECS]

    other-os -.-> uos[Install on UOS]
    other-os -.-> oracle[Install on<br>Oracle Linux]
    other-os -.-> tencent[Install on<br>TencentOS Server]
    other-os -.-> other[Install on<br>Other Linux]

click arch "commercial/deploy-arch/"
click deploy "commercial/deploy-requirements/"
click prepare "commercial/prepare/"
click download "commercial/start-install/#download-offline-package"
click config "commercial/start-install/#edit-clusterconfigyaml"
click install "commercial/start-install/#install"
click ocp "k8s-install/ocp-install-dce5.0/"
click ali "k8s-install/ecs-install-dce5.0/"
click uos "os-install/uos-v20-install-dce5.0/"
click oracle "os-install/oracleLinux-install-dce5.0/"
click tencent "os-install/TencentOS-install-dce5.0/"
click other "os-install/otherlinux/"
```

## Offline Upgrade for Sub-modules

Each sub-module provides a standalone offline package, which you can download and upgrade as needed.

<div class="grid cards" markdown>

- :material-microsoft-azure-devops: [Download Workbench](../download/modules/amamba.md) | [Offline Upgrade](../amamba/offline-upgrade.md)
- :octicons-container-16: [Download Container Management](../download/modules/kpanda.md) | [Offline Upgrade](../kpanda/intro/offline-upgrade.md)
- :material-cloud-check: [Download MultiCloud Management](../download/modules/kairship.md) | [Offline Upgrade](../kairship/intro/offline-upgrade.md)
- :material-warehouse: [Download Container Registry](../download/modules/kangaroo.md) | [Offline Upgrade](../kangaroo/intro/upgrade.md)
- :material-dot-net: [Download Network](../download/modules/spidernet.md) | [Offline Upgrade](../network/intro/offline.md)
- :material-database: [Download HwameiStor](https://github.com/hwameistor/hwameistor/releases) | [Install HwameiStor](https://hwameistor.io/docs/category/installation)
- :fontawesome-solid-computer: [Download Virtual Machine](../download/modules/virtnest.md) | [Offline Upgrade](../virtnest/install/offline-install.md)
- :material-engine: [Download Microservice Engine](../download/modules/skoala.md) | [Offline Upgrade](../skoala/quickstart/skoala-init.md)
- :material-table-refresh: [Download Service Mesh](../download/modules/mspider.md) | [Offline Upgrade](../mspider/install/offline-upgrade.md)
- :material-text-search: [Download Elasticsearch](../download/modules/middleware/elasticsearch.md) | [Offline Upgrade](../middleware/elasticsearch/intro/offline-install.md)
- :material-message-fast: [Download Kafka](../download/modules/middleware/kafka.md) | [Offline Upgrade](../middleware/kafka/intro/offline-install.md)
- :material-server: [Download MinIO](../download/modules/middleware/minio.md) | [Offline Upgrade](../middleware/minio/intro/offline-install.md)
- :material-leaf: [Download MongoDB](../download/modules/middleware/mongodb.md) | [Offline Upgrade](../middleware/mongodb/intro/offline-install.md)
- :material-database: [Download MySQL](../download/modules/middleware/mysql.md) | [Offline Upgrade](../middleware/mysql/intro/offline-install.md)
- :material-elephant: [Download PostgreSQL](../download/modules/middleware/postgresql.md) | [Offline Upgrade](../middleware/postgresql/intro/offline-install.md)
- :material-rabbit: [Download RabbitMQ](../download/modules/middleware/rabbitmq.md) | [Offline Upgrade](../middleware/rabbitmq/intro/offline-install.md)
- :material-lightning-bolt: [Download Redis](../download/modules/middleware/redis.md) | [Offline Upgrade](../middleware/redis/intro/offline-install.md)
- :material-rocket-launch: [Download RocketMQ](../download/modules/middleware/rocketmq.md) | [Offline Upgrade](../middleware/rocketmq/intro/offline-install.md)
- :fontawesome-brands-edge-legacy: [Download Cloud Edge Collaboration](../download/modules/kant.md) | [Offline Upgrade](../kant/intro/offline-upgrade.md)
- :material-devices: [Download Device Management](../download/modules/topohub.md) | [Offline Upgrade](../topohub/intro/install.md)
- :material-monitor-dashboard: [Download Insight](../download/modules/insight.md) | [Offline Upgrade](../insight/quickstart/install/offline-install.md)
- :fontawesome-solid-user-group: [Download Global Management](../download/modules/ghippo.md) | [Offline Upgrade](../ghippo/install/offline-install.md)

</div>

After upgrading a sub-module, if you need to adjust the license, contact the DaoCloud licensing team: email info@daocloud.io or call 400 002 6898.

## Contact us

The installation process of DCE may change. Please bookmark this page and follow the update information.

- If you have any installation or usage problems, please
  [give us a feedback](https://github.com/DaoCloud/DaoCloud-docs/issues).

[Download Center](https://docs.daocloud.io/en/download/){ .md-button }
[Learn about d.run Token Factory](https://docs.daocloud.io/en/tf/){ .md-button }
[Learn about d.run AI OS](https://docs.daocloud.io/en/drun/){ .md-button }
