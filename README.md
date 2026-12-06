# OTel Demo + Prometheus / Loki / Tempo / Grafana

Prérequis : kubectl, helm >= 3.12, helmfile (+ plugin helm-diff).

    minikube start --cpus=4 --memory=12288 --disk-size=40g
    helmfile apply
    kubectl -n monitoring port-forward svc/prometheus-stack-grafana 3000:80   # admin / change-me
    kubectl -n otel-demo  port-forward svc/frontend-proxy 8080:8080           # http://localhost:8080

Flux :
- microservices --OTLP--> otel-collector
- otel-collector --> Tempo (traces, OTLP gRPC :4317)
- otel-collector --> Prometheus (métriques OTLP, /api/v1/otlp, dont métriques de spans)
- otel-collector --> Loki (logs OTLP, /otlp)
- Tempo --remote_write--> Prometheus (service graph)
- Grafana lit Prometheus, Loki et Tempo (datasources provisionnées)

Notes :
- Versions de charts épinglées dans helmfile.yaml (loki 21.6.6, tempo 3.2.1,
  kube-prometheus-stack 94.5.0, opentelemetry-demo 0.42.8).
- Le chart opentelemetry-demo ne supporte pas l'upgrade : pour le redéployer,
  `helmfile -l name=otel-demo destroy` puis `helmfile apply`.
- Les routes /grafana et /jaeger du frontend-proxy ne sont pas utilisables
  (composants désactivés) : utiliser le port-forward Grafana ci-dessus.
- Service Tempo : HTTP 3200, OTLP gRPC 4317, OTLP HTTP 4318.
- Changer le mot de passe Grafana (adminPassword) hors usage local.
