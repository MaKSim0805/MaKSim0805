# Maksim Evsevev

**DevOps Engineer · CI/CD, Kubernetes & Release Engineering**  
Belgrade, Serbia · Open to remote roles · [LinkedIn](https://www.linkedin.com/in/maksim-evsevev/)

I build and troubleshoot CI/CD pipelines for a banking product with 94 microservices. My work covers test and load-testing environments, from publishing container images to deploying services with Helm on OpenShift.

I use Jenkins, GitLab CI/CD and TeamCity at work. In my own projects, I explore how automated checks can catch failures in data pipelines and AI tools.

## Selected projects

### [Realtime Anomaly Ops](https://github.com/MaKSim0805/realtime-anomaly-ops)

**Can a latency spike make it all the way to an actionable alert?**  
The CI workflow starts a Redpanda stack with Docker Compose and injects synthetic telemetry. The smoke test waits up to 45 seconds for a matching alert and checks its severity, value and source.

[Read the smoke test](https://github.com/MaKSim0805/realtime-anomaly-ops/blob/main/src/smoke.py) · [View CI runs](https://github.com/MaKSim0805/realtime-anomaly-ops/actions)

### [Demand Forecasting Platform](https://github.com/MaKSim0805/demand-forecasting-platform)

**When should a new model replace the previous one?**  
The training pipeline holds out the last 30 days of synthetic sales data. It saves a candidate only if its mean absolute error beats a forecast that repeats the last observation. A FastAPI endpoint exposes model readiness for Prometheus.

[Read the validation code](https://github.com/MaKSim0805/demand-forecasting-platform/blob/main/src/train.py) · [View CI runs](https://github.com/MaKSim0805/demand-forecasting-platform/actions)

### [Document Intelligence Ops](https://github.com/MaKSim0805/document-intelligence-ops)

**When should a classifier defer to a human?**  
This FastAPI demo routes English and Russian text. A regression test catches false confidence on unfamiliar words. Uncertain cases go to SQLite for review, and a Prometheus metric reports whether the model is ready.

[Review workflow](https://github.com/MaKSim0805/document-intelligence-ops/blob/main/tests/test_reviews_api.py) · [Описание на русском](https://github.com/MaKSim0805/document-intelligence-ops/blob/main/README.ru.md)
