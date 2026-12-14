# Kubernetes Monitoring Lab (`k8s-monitoring-lab`)

Развёртывание стека мониторинга **Prometheus + Grafana** в Kubernetes с помощью **Helm (`kube-prometheus-stack`)** и оптимизированной конфигурации `values.yaml` для локального кластера.

## Что настроено в `values.yaml`
* **Оптимизация ресурсов:** заданы `requests` и `limits` по CPU/RAM для Prometheus и Grafana, срок хранения метрик (`retention`) сокращён до 2 дней.
* **Очистка от лишних компонентов:** отключены `alertmanager`, `kubeEtcd`, `kubeScheduler` и `kubeControllerManager`.
* **Встроенный Ingress:** настроен доступ к Grafana по локальному домену `grafana.local` через NGINX Ingress Controller.
* **GitHub Actions CI:** автоматическая валидация рендера шаблонов `kube-prometheus-stack` с кастомным `values.yaml`.

## Деплой и обновление
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  -f values.yaml
```
