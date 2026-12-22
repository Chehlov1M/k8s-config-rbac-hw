# Домашнее задание: Настройка приложений и управление доступом в Kubernetes

**Кластер:** MicroK8S (single-node, нода `misha`, IP `192.168.0.16`)
**CNI:** Calico
**Ingress-контроллер:** Traefik (в namespace `ingress`)
**Выполнил:** Миша

## Задание 1: Deployment с ConfigMap (nginx + multitool)

### Манифесты

- [task1-configmap/configmap-web.yaml](task1-configmap/configmap-web.yaml) — ConfigMap `web-content` со страницей `index.html`
- [task1-configmap/nginx-configmap.yaml](task1-configmap/nginx-configmap.yaml) — ConfigMap `nginx-config` с `default.conf`
- [task1-configmap/deployment.yaml](task1-configmap/deployment.yaml) — Deployment `web-app` с двумя контейнерами: nginx (порт 80) и multitool (порт 8080)
- [task1-configmap/service.yaml](task1-configmap/service.yaml) — Service `web-app-svc`

Ключевые моменты решения:

- страница из ConfigMap подключается как volume в `/usr/share/nginx/html` — nginx отдаёт её вместо дефолтной;
- конфиг nginx из ConfigMap `nginx-config` подключён в `/etc/nginx/conf.d`;
- multitool слушает 8080 (`HTTP_PORT=8080`), чтобы не конфликтовать с nginx за порт 80 внутри пода.

### Применение

```bash
kubectl apply -f task1-configmap/configmap-web.yaml -f task1-configmap/nginx-configmap.yaml
kubectl apply -f task1-configmap/deployment.yaml -f task1-configmap/service.yaml
```

### Проверка

```bash
kubectl get pods -l app=web-app
# web-app-7d74b4d567-xxxxx   2/2   Running

# curl изнутри пода (контейнер multitool):
kubectl exec deploy/web-app -c multitool -- curl -s http://localhost:80

# curl снаружи через port-forward:
kubectl port-forward svc/web-app-svc 8081:80 &
sleep 2
curl http://localhost:8081
```

Результат — страница из ConfigMap:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Страница из ConfigMap</title>
</head>
<body>
  <h1>Привет от Kubernetes!</h1>
  <p>Эта страница подключена через ConfigMap web-content</p>
</body>
</html>
```

### Скриншоты

![Проверка страницы из ConfigMap через curl](screenshots/task1-curl.png)

---

## Задание 2: HTTPS с Secret (TLS)

### Генерация сертификата

```bash
cd task2-tls
mkdir -p certs

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/tls.key -out certs/tls.crt -subj "/CN=myapp.example.com"

kubectl create secret tls tls-secret \
  --cert=certs/tls.crt --key=certs/tls.key \
  --dry-run=client -o yaml > secret-tls.yaml
```

### Манифесты

- [task2-tls/secret-tls.yaml](task2-tls/secret-tls.yaml) — Secret `tls-secret` типа `kubernetes.io/tls` (создан командой выше, поля `data` заполнены base64 автоматически)
- [task2-tls/ingress-tls.yaml](task2-tls/ingress-tls.yaml) — Ingress `web-app-ingress`:
  - `ingressClassName: nginx`
  - секция `tls` с `secretName: tls-secret` и host `myapp.example.com`
  - маршрутизация на Service `web-app-svc:80` из задания 1
  - аннотация `ssl-redirect: "true"`

### Применение

```bash
microk8s enable ingress
kubectl apply -f task2-tls/secret-tls.yaml -f task2-tls/ingress-tls.yaml
kubectl get pods -n ingress   # контроллер в Running
```

### Проверка

IP ноды добавлен в `/etc/hosts`:

```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
echo "$NODE_IP myapp.example.com" | sudo tee -a /etc/hosts
```

Проверка HTTPS:

```bash
curl -kv https://myapp.example.com
```

Результат:

- рукопожатие по TLSv1.3, ALPN — HTTP/2;
- `Server certificate: subject: CN=myapp.example.com, issuer: CN=myapp.example.com` — отдаётся наш самоподписанный сертификат из Secret `tls-secret`, а не дефолтный сертификат контроллера;
- `HTTP/2 200`, в теле — страница из ConfigMap;
- предупреждение `SSL certificate verification failed, continuing anyway!` ожидаемо: сертификат самоподписанный, проверка выполнялась с `-k`.

### Скриншоты

![curl -kv https://myapp.example.com](screenshots/task2-curl.png)

---

## Задание 3: RBAC — пользователь developer

### Включение RBAC в microk8s

```bash
microk8s enable rbac
# Reconfiguring apiserver → Restarting apiserver → RBAC is enabled
```

### Генерация сертификата пользователя

```bash
cd task3-rbac
mkdir -p certs

openssl genrsa -out certs/developer.key 2048
openssl req -new -key certs/developer.key -out certs/developer.csr -subj "/CN=developer"
openssl x509 -req -in certs/developer.csr \
  -CA /var/snap/microk8s/current/certs/ca.crt \
  -CAkey /var/snap/microk8s/current/certs/ca.key \
  -CAcreateserial -out certs/developer.crt -days 365
sudo chown $USER: certs/developer.crt
```

CN=`developer` — именно по нему кластер определяет пользователя.

### Манифесты

- [task3-rbac/role-pod-reader.yaml](task3-rbac/role-pod-reader.yaml) — Role `pod-reader` в namespace `default`:
  - `pods`: verbs `get`, `list`, `watch`
  - `pods/log`: verbs `get`, `list`
- [task3-rbac/rolebinding-developer.yaml](task3-rbac/rolebinding-developer.yaml) — RoleBinding `developer-can-read-pods`: привязывает Role `pod-reader` к User `developer`

```bash
kubectl apply -f task3-rbac/role-pod-reader.yaml -f task3-rbac/rolebinding-developer.yaml
```

### Настройка kubectl для пользователя

```bash
kubectl config set-credentials developer \
  --client-certificate=certs/developer.crt \
  --client-key=certs/developer.key \
  --embed-certs=true

kubectl config set-context developer-context \
  --cluster=microk8s-cluster \
  --user=developer \
  --namespace=default

kubectl config use-context developer-context
```

### Проверка прав

Разрешённые действия (Role даёт доступ):

```bash
kubectl get pods                      # список подов
kubectl logs -l app=web-app           # логи подов
kubectl describe pod -l app=web-app   # описание подов
```

Запрещённые действия (RBAC возвращает Forbidden):

```bash
kubectl get secrets                   # Forbidden: User "developer" cannot list resource "secrets"
kubectl delete pod -l app=web-app     # Forbidden: User "developer" cannot delete resource "pods"
```

Важно: при попытке удаления под реально **не удаляется** — ReplicaSet продолжает им управлять, RBAC блокирует запрос на уровне API-сервера.

Возврат в административный контекст:

```bash
kubectl config use-context microk8s
```

### Скриншоты

![Разрешённые действия developer](screenshots/task3-allowed.png)
![Запрещённые действия developer — Forbidden](screenshots/task3-forbidden.png)
