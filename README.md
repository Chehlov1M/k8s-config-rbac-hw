# Домашнее задание: ConfigMaps, Secrets и RBAC в Kubernetes

Кластер: MicroK8S. Все команды выполнялись из корня репозитория.

## Задание 1: Deployment + ConfigMap

### Манифесты
[task1-configmap/configmap-web.yaml](task1-configmap/configmap-web.yaml)
[task1-configmap/deployment.yaml](task1-configmap/deployment.yaml)

### Применение
\`\`\`bash
kubectl apply -f task1-configmap/configmap-web.yaml
kubectl apply -f task1-configmap/deployment.yaml -f task1-configmap/service.yaml
\`\`\`

### Проверка
\`\`\`bash
kubectl port-forward svc/web-app-svc 8081:80 &
curl http://localhost:8081
\`\`\`

![Проверка страницы из ConfigMap](screenshots/task1_curl.png)

---

## Задание 2: HTTPS с Secret

### Генерация сертификата
\`\`\`bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout task2-tls/certs/tls.key -out task2-tls/certs/tls.crt \
  -subj "/CN=myapp.example.com"

kubectl create secret tls tls-secret \
  --cert=task2-tls/certs/tls.crt --key=task2-tls/certs/tls.key \
  --dry-run=client -o yaml > task2-tls/secret-tls.yaml
\`\`\`

### Манифесты
[task2-tls/secret-tls.yaml](task2-tls/secret-tls.yaml)
[task2-tls/ingress-tls.yaml](task2-tls/ingress-tls.yaml)

### Проверка
![curl -kv https://myapp.example.com](screenshots/task2_curl.png)

---

## Задание 3: RBAC

### Генерация сертификата пользователя
(команды openssl genrsa / req / x509 — как выше)

### Манифесты
[task3-rbac/role-pod-reader.yaml](task3-rbac/role-pod-reader.yaml)
[task3-rbac/rolebinding-developer.yaml](task3-rbac/rolebinding-developer.yaml)

### Проверка прав
\`\`\`bash
kubectl config use-context developer-context
kubectl get pods        # ок
kubectl delete pod ...  # Forbidden
\`\`\`

![Разрешённые действия](screenshots/task3_allowed.png)
![Запрещённые действия](screenshots/task3_forbidden.png)
