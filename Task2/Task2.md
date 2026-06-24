# Динамическое масштабирование контейнеров

## Часть 1. Динамическая маршрутизация на основании показателей утилизации памяти

1. Поднимите локальный кластер Kubernetes в Minikube.

```
minikube start
```

2. Активируйте metrics-server.
```
minikube addons enable metrics-server
```

3. [Манифест](https://github.com/tammaco/architecture-insuretech/Task2/deployment.yaml) развёртывания (Deployment) Kubernetes для запуска тестового приложения.

Применение манифеста:

```
kubectl apply -f deployment.yaml
```

Проверка:

```
kubectl get deployment scaletestapp
```

4. [Манифест](https://github.com/tammaco/architecture-insuretech/Task2/service.yaml) сервиса (Service) для доступа к приложению.

Применение манифеста:

```
kubectl apply -f service.yaml
```

Проверка:

```
minikube service scaletestapp --url
```

5. [Манифест] (https://github.com/tammaco/architecture-insuretech/Task2/hpa.yaml) HPA.

Применение манифеста:

```
kubectl apply -f hpa.yaml
```

Проверка:

```
kubectl get hpa
```


[Cкриншоты дашборда](https://github.com/tammaco/architecture-insuretech/Task2/screenshots/hpa_test.png) изменения количества реплик базы данных в ответ на сгенерированную нагрузку.
HPA настроен, работает, но масштабирования не происходит, так как метрики памяти не достигают порога даже с такими настройками:

```
Ramping to 100000 users at a rate of 5000.00 per second
```

## Часть 2. Динамическая маршрутизация на основании показателей количества запросов в секунду

[Cкриншот] (https://github.com/tammaco/architecture-insuretech/Task2/screenshots/prometheus_graph.png) интерфейса с метриками.

В манифесте блок

```
 - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

заменён на:

```
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```


Применение манифеста:

```
kubectl apply -f hpa.yaml
```

Обновлён deployment.yaml, блок:

```
resources:
          requests:
            memory: 30Mi
          limits:
            memory: 30Mi
```

заменён на:

```
resources:
          requests:
            cpu: "100m"         
            memory: "30Mi"
          limits:
            cpu: "200m"          
            memory: "30Mi"
```

Применение манифеста:

```
kubectl apply -f deployment.yaml
```

[Cкриншоты дашборда](https://github.com/tammaco/architecture-insuretech/Task2/screenshots/hpa_rpc.png) изменения количества реплик базы данных в ответ на сгенерированную нагрузку.