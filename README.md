# Домашнее задание к занятию «Установка Kubernetes»

## Задание 1: Установить кластер k8s с 1 master node

Кластер развёрнут с помощью kind (Kubernetes in Docker) с использованием containerd как CRI.

Конфигурация кластера (kind-5nodes.yaml):

\```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
- role: worker
- role: worker
\```

Создание кластера:

![Создание кластера](screenshots/k8s_install_nodes.png)

Итог: 1 master node (control-plane) и 4 worker nodes. CRI — containerd, etcd запущен на master.
