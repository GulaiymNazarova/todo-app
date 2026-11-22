Лабораторная работа 7 ToDo backend в minikube

Назарова Гулайым

Задание 1. Запуск minikube

![скрин 1](img/screen1.jpg)

Сколько узлов в кластере?
Один узел, он называется minikube.

Компоненты control plane:
kube-apiserver, etcd, kube-scheduler, kube-controller-manager.

Задание 2. Pod без Deployment

![скрин 2](img/screen2.jpg)

Появился ли Pod снова после удаления? Почему?
Нет, не появился. Я создала Pod напрямую, и за ним никто не следит, поэтому после удаления новый не создался.

Задание 3. Backend в Kubernetes

Файл манифеста: k8s/backend.yaml

![скрин 3](img/screen3.jpg)

![скрин 4](img/screen4.jpg)

Задание 4. Самовосстановление

![скрин 5](img/screen5.jpg)

Совпадает ли имя нового Pod со старым?
Нет. Я удалила todo-backend-5868775c7-47kbh, а новый получил имя todo-backend-5868775c7-rrxp4.

Кто создал новый Pod и почему? Чем отличается от задания 2?
Новый Pod создал Deployment, потому что в манифесте указано replicas: 2 и он следит, чтобы Pod-ов всегда было два. В задании 2 Deployment не было, поэтому удалённый Pod никто не вернул.
