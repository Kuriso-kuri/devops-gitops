# ПР15 — Kubernetes и GitOps

Учебный кластер `devops15` (k3d/K3s), приложение Nginx и Argo CD.
Желаемое состояние приложения хранится в `k8s/` ветки `main`.
Argo CD читает публичный репозиторий по HTTPS без PAT и webhook.

## Среда

Проверено с Docker Desktop 29.9.3 (Linux engine), k3d 5.9.0,
kubectl 1.35.9 и `rancher/k3s:v1.35.9-k3s1`.
Вместо преобразования существующей Ubuntu WSL1 использованы Windows-бинарные
файлы k3d/kubectl. Репозиторий размещён в домашнем каталоге WSL.
Ниже приведён синтаксис PowerShell; пути к установленным инструментам
при необходимости замените своими.

```powershell
$k3d = "$env:USERPROFILE/.local/bin/k3d.exe"
$kubectl = "$env:USERPROFILE/.local/bin/kubectl-1.35.exe"
& $k3d cluster create devops15 --servers 1 --agents 0 --image rancher/k3s:v1.35.9-k3s1 --api-port 127.0.0.1:6550 --k3s-arg '--disable=traefik@server:0' --k3s-arg '--disable=servicelb@server:0' --wait --timeout 180s
& $kubectl config use-context k3d-devops15
& $kubectl --context k3d-devops15 get nodes
```

Если кластер уже существует, используйте `k3d cluster start devops15`.
Все дальнейшие команды направляются только в выделенный контекст
`k3d-devops15`. Старую ВМ курса можно штатно выключить для освобождения памяти.

## Импорт образа и первоначальное развёртывание

```powershell
docker pull nginx:1.31.10-alpine
docker image save --platform linux/amd64 -o nginx-amd64.tar nginx:1.31.10-alpine
& $k3d image import ./nginx-amd64.tar -c devops15
docker exec k3d-devops15-server-0 crictl images
& $kubectl --context k3d-devops15 create namespace devops-demo
& $kubectl --context k3d-devops15 -n devops-demo apply --dry-run=server -f k8s/
& $kubectl --context k3d-devops15 -n devops-demo apply -f k8s/
& $kubectl --context k3d-devops15 -n devops-demo rollout status deployment/demo-web --timeout=180s
& $kubectl --context k3d-devops15 -n devops-demo get deploy,rs,pods,svc
& $kubectl --context k3d-devops15 -n devops-demo get endpointslice -l kubernetes.io/service-name=demo-web
```

Архив выбран для одной платформы: при прямом импорте образа из Docker
наблюдалась ошибка недостающего digest, хотя k3d завершался с кодом 0.
Успех проверяется по выводу импорта и наличию образа в CRI узла.
Архив не добавляется в Git. При первоначальном запуске также потребовались
предзагрузка штатного образа CoreDNS и stop/start кластера.

В отдельных терминалах:

```powershell
& $kubectl --context k3d-devops15 -n devops-demo port-forward --address 127.0.0.1 svc/demo-web 18015:80
curl.exe --noproxy '*' --fail http://127.0.0.1:18015/
& $kubectl --context k3d-devops15 -n devops-demo exec deployment/demo-web -- wget -qO- http://demo-web/
```

Порт 18015 выбран после ошибки привязки 8080. Service — ClusterIP,
селектор `app: demo-web` выбирает две готовые реплики. Port-forward обращается
к одному выбранному Pod; это не проверка балансировки между всеми репликами.
Версию страницы задаёт `APP_VERSION`, образ Nginx не пересобирается.
Requests: 50m CPU, 32Mi RAM; limits: 200m CPU, 128Mi RAM на контейнер.
Readiness probe проверяет HTTP `/` на порту 80.

## Argo CD

```powershell
curl.exe --fail --location https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.1/manifests/install.yaml -o argocd-install.yaml
& $kubectl --context k3d-devops15 create namespace argocd
& $kubectl --context k3d-devops15 -n argocd apply --server-side --force-conflicts -f argocd-install.yaml
& $kubectl --context k3d-devops15 -n argocd rollout status deployment/argocd-server --timeout=300s
& $kubectl --context k3d-devops15 -n argocd rollout status deployment/argocd-repo-server --timeout=300s
& $kubectl --context k3d-devops15 -n argocd rollout status statefulset/argocd-application-controller --timeout=300s
& $kubectl --context k3d-devops15 apply -f argocd/application.yml
& $kubectl --context k3d-devops15 -n argocd port-forward --address 127.0.0.1 svc/argocd-server 18016:443
```

Адрес интерфейса — https://127.0.0.1:18016, логин `admin`.
Начальный пароль получите локально из `argocd-initial-admin-secret`.
Не публикуйте пароль, kubeconfig или содержимое Secret. Локальная установка
использует самоподписанный сертификат; не отключайте проверку TLS глобально.

При первоначальной настройке Git fetch из repo-server завершался ошибкой GnuTLS.
Пробное клонирование с HTTP/1.1 прошло успешно. Для этой среды применён патч
`argocd/repo-server-http1-patch.yml`:

```powershell
& $kubectl --context k3d-devops15 -n argocd patch deployment argocd-repo-server --type strategic --patch-file argocd/repo-server-http1-patch.yml
& $kubectl --context k3d-devops15 -n argocd rollout status deployment/argocd-repo-server --timeout=180s
```

Он задаёт Git `http.version=HTTP/1.1` через переменные `GIT_CONFIG_*`;
проверка сертификатов сохранена. После исправления транспорта первоначальный
кэш Application перечитан через `argocd.argoproj.io/refresh=hard`.
Во время опыта обновления версии ручные Sync и Refresh не применяются.

## Эксперименты

После подключения Argo CD изменения приложения выполняются через Git.
Application отслеживает `main`, путь `k8s`, namespace `devops-demo`;
включены auto-sync и `selfHeal: true`, `prune: false`.

1. Измените только `APP_VERSION` с 1.0.0 на 1.1.0, сделайте commit/push.
   Дождитесь автоматического обнаружения SHA, Synced/Healthy и новых Pod.
   Перезапустите port-forward и проверьте `version=1.1.0`.
2. Выполните `kubectl --context k3d-devops15 -n devops-demo scale deployment/demo-web --replicas=1`.
   Не масштабируйте обратно вручную. Self-heal должен вернуть значение 2 из Git;
   Git SHA при этом не меняется. Без Argo CD Kubernetes поддерживал бы заданную
   вручную одну реплику.
3. Отдельным коммитом замените образ на `nginx:devops-nonexistent-15`.
   Дождитесь обнаружения SHA, исследуйте Events нового Pod и ImagePullBackOff.
   Старые готовые Pod могут продолжать обслуживать запросы. Synced означает
   соответствие Git, Healthy — работоспособность: это разные проверки.
4. Отмените именно ошибочный коммит через `git revert`, отправьте новый SHA
   и дождитесь автоматического восстановления. Не используйте `kubectl set image`.

Удаление отдельного Pod отличается от изменения `spec.replicas`: ReplicaSet
сам создаёт замену по неизменному шаблону и числу реплик, без self-heal Argo CD.
`prune: false` не удаляет автоматически управляемые объекты, исключённые из Git.

## Завершение и возобновление

Остановите оба port-forward и выполните `k3d cluster stop devops15`.
Сохраните кластер до окончания КР4; не выполняйте `cluster delete`.
Для продолжения запустите кластер, выберите контекст, проверьте Ready и Argo CD,
затем повторно откройте нужные пробросы портов. Стек Prometheus на старой ВМ
самостоятельно не начинает собирать метрики k3d.
