# Домашнее задание к занятию «Helm - Викторов Михаил»

### Задание 1. Подготовить Helm-чарт для приложения

1. Необходимо упаковать приложение в чарт для деплоя в разные окружения. 
2. Каждый компонент приложения деплоится отдельным deployment’ом или statefulset’ом.
3. В переменных чарта измените образ приложения для изменения версии.

------
### Задание 2. Запустить две версии в разных неймспейсах

1. Подготовив чарт, необходимо его проверить. Запуститe несколько копий приложения.
2. Одну версию в namespace=app1, вторую версию в том же неймспейсе, третью версию в namespace=app2.
3. Продемонстрируйте результат.

---

## Решение

## Задание 1. Подготовить Helm-чарт для приложения

Чарт [`netology-web`](chart/) разворачивает два компонента. `frontend` запускает nginx, `backend` - multitool. У каждого компонента свой Deployment и Service типа `ClusterIP`.

- [Chart.yaml](chart/Chart.yaml) - описание чарта версии `0.1.0`.
- [values.yaml](chart/values.yaml) - базовые образы и число реплик каждого компонента.
- [preview.yaml](environments/preview.yaml) - переопределение `components.frontend.image.tag` для второй версии.
- [Deployment](chart/templates/deployments.yaml), [Service](chart/templates/services.yaml), [проверка Helm](chart/templates/test.yaml).

В базовых значениях указан `nginx:1.28.3-alpine`, в `preview.yaml` - `nginx:1.30.0-alpine`. Версию приложения изменил через значения чарта. `helm lint` прошёл для обоих наборов значений, `helm template` показал два Deployment с нужными образами, а `helm package` собрал архив чарта. [Документация Helm о чартах](https://helm.sh/docs/topics/charts/)

![Проверка чарта и образов в сгенерированных манифестах](shots/01-chart.png)

## Задание 2. Запустить две версии в разных неймспейсах

Из каталога этой работы выполнил следующие команды.

```bash
helm upgrade --install web ./chart -n app1 --create-namespace --wait --timeout 120s
helm upgrade --install web-preview ./chart -n app1 -f environments/preview.yaml --wait --timeout 120s
helm upgrade --install web ./chart -n app2 --create-namespace --wait --timeout 120s
```

| Пространство имён | Релиз | Версия nginx |
| --- | --- | --- |
| `app1` | `web` | `1.28.3` |
| `app1` | `web-preview` | `1.30.0` |
| `app2` | `web` | `1.28.3` |

`helm list` показал три релиза в состоянии `deployed`. `kubectl` подтвердил готовность всех шести Deployment, а `nginx -v` внутри каждого Пода с nginx показал указанную в таблице версию. Версию запущенного приложения проверял по образу и выводу `nginx -v`.

![Три релиза в app1 и app2, образы и версии nginx](shots/02-releases.png)

Для каждого релиза выполнил `helm test --logs`. Тестовый Под обращается к двум Service своего релиза и проверяет, что nginx отдаёт страницу `Welcome to nginx!`, а multitool - страницу `WBITT Network MultiTool`. Все три проверки прошли.

![Установка и HTTP-проверки web в app1](shots/03-app1-web.png)

![Установка и HTTP-проверки web-preview в app1](shots/04-app1-preview.png)

![Установка и HTTP-проверки web в app2](shots/05-app2-web.png)
