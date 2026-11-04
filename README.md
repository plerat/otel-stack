# OTel Demo + Prometheus / Loki / Tempo / Grafana

Prérequis : kubectl, helm >= 3.12, helmfile (+ plugin helm-diff).
    minikube start --cpus=4 --memory=10240 --disk-size=40g
    helmfile apply
    kubectl -n monitoring port-forward svc/prometheus-stack-grafana 3000:80   # admin / change-me
    kubectl -n otel-demo  port-forward svc/frontend-proxy 8080:8080           # http://localhost:8080

Flux : microservices --OTLP--> otel-collector --> Tempo (traces) / Prometheus (métriques OTLP) / Loki (logs OTLP)

Points à vérifier selon vos versions de charts :
- clés de pipelines/receivers du Collector (helm show values open-telemetry/opentelemetry-demo)
- enableOTLPReceiver (kube-prometheus-stack) / Prometheus >= 2.47
- port HTTP du service Tempo (3100 dans le chart grafana/tempo)
