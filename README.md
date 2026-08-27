[[_TOC_]]

# Возможности и описание компонентов

Код в этом репозитории позволяет развернуть и управлять конфигурацией типового окружения для разработки и запуска сервисов c использованием скриптов Ansible. Используемый подход реализует концепцию Инфраструктура как Код (IaC). Любые настройки окружения и низлежащей инфраструктуры следует производить исключительно путём внесения изменения в этот репозиторий с последующим запуском запуском Ansible.

## Ansible

Для управления конфигурациями выбран наиболее популярный инструмент  [Ansible](https://docs.ansible.com/ansible/latest/getting_started/index.html). Он позволяет автоматизировать создание и конфигурирования окружения идемпотентным и воспроизводимым образом.

### Playbook и Role

Основной исполняемой единицей автоматизации являются  [playbook](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html), они располагаются в директории [playbooks](playbooks/) и связывают группы хостов с задачами и ролями, которые нужно применить на этих хостах.

Роли это набор последовательных задач и конфигурации, приводящие хост к одному конкретному состоянию. Все наши роли располагаются в [playbooks/roles](playbooks/roles/). Такой путь выбран для простоты интеграции с Kubespray (см. ниже), который запускается в контейнере.

Playbook и роли являются общими для всех окружений и никак не отличаются, все отличия в конфигурации и списке хостов должны содержаться в Inventory.

### Inventory

[Inventory](https://docs.ansible.com/ansible/latest/inventory_guide/index.html) содержит набор хостов и настроек для конкретного окружения. Для каждого окружения (например development, test, uat, stage, production) нужно создать отдельную директорию в [inventories](inventories/) и указывать этот путь при запуске Ansible.

Inventory состоит из двух частей:
- файла _hosts.yaml_, который содержит список всех хостов окружения, разнесённых по определённым группам, например: [inventories/dev/hosts.yaml](inventories/dev/hosts.yaml);
- папки или файла с настройками для каждой группы хостов в директории _group_vars_, при этом имя папки или файла должно совпадать с именем группы в файле _hosts.yaml_.

### Хранение секретов

Ansible позволяет безопасно хранить секреты в своём [Inventory](https://docs.ansible.com/ansible/latest/getting_started/get_started_inventory.html) с использованием механизма [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html). Принцип работы заключается в шифровании чувствительных данных с использованием симметричного шифра AES256. Ключ шифрования известен только администратору и вводится вручную по запросу при запуске playbook. Запрос ключа выполняется при передаче параметра `--ask-vault-password`. При этом, в случае наличия шифрованных секретов в Inventory, запуск playbook без указания ключа шифрования невозможен.

Для шифрования пароя:
```bash
ansible-vault encrypt_string --ask-vault-pass --name 'name'
```

Чтобы посмотреть зашифрованный пароль, можно использовать команду:
```bash
echo '$ANSIBLE_VAULT;1.1;AES256
        33383162363338336366663363383065323164343039336134663931623736366663643362643331
        6631'| tr -d ' ' |
ansible-vault decrypt && echo
 ```

### Доступ на хосты

Ansible подключается к конфигурируемым хостам по протоколу SSH, используя логин и пароль заданные в Ansible inventory по пути _inventories/ОКРУЖЕНИЕ/group_vars/all/ansible.yaml_, например: [inventories/dev/group_vars/all/ansible.yaml](inventories/dev/group_vars/all/ansible.yaml).

## Kubespray

Основным компонентом нашего окружения является кластер Kuberntes, которые позволяет управлять жизненным циклом разрабатываемых, инфраструктурных и вспомогательных сервисов, расположенных в контейнерах, а также предоставляет ряд [дополнительных возможностей](https://kubernetes.io/docs/concepts/overview/#why-you-need-kubernetes-and-what-can-it-do).

Для повышения лёгкости развёртывания и сопровождения кластеров Kubernetes, был выбран рекомендуемый разработчиками инструмент [Kubespray](https://kubernetes.io/docs/setup/production-environment/tools/kubespray/). Так как каждая версия Kubespray имеет привязку к чётко заданной версии и набору модулей/коллекций Ansible, то для удобства этот инструмент предлагается в виде готового образа Docker, содержащего все необходимые зависимости нужных версий.

Все имена конфигурационных файлов совпадают с предлагаемыми Kubespray. Пример с большим списоком возможных переменных и имён файлов можно увидеть в [официальном репозитории Kubespray](https://github.com/kubernetes-sigs/kubespray/tree/master/inventory/sample). 

__Роль__: нет, используется Kubespray.  
__Конфигурация__: _inventories/ОКРУЖЕНИЕ/group_vars/k8s_cluster/*_  
__Пример конфигурации__: [inventories/dev/group_vars/k8s_cluster](inventories/dev/group_vars/k8s_cluster)

>**Примечание**
Единственным исключением является файл _npfpens_kube_addon.yaml_, это файл не для Kubespray, а для конфигурирования наших дополнительных компонент (см. ниже).

## Ansible роль common

Предназначена для включения во все playbooks и осуществляет базовые настройки, общие для абсолютно всех серверов в окружении. Также содержит общие переменные, для переиспользования в других ролях.

__Роль__: [playbooks/roles/common](playbooks/roles/common)  
__Конфигурация__: _inventories/ОКРУЖЕНИЕ/group_vars/all/common.yaml_  
__Пример конфигурации__: [inventories/dev/group_vars/all/common.yaml](inventories/dev/group_vars/all/common.yaml)

## Ansible роль nfs

Роль служит для создания NFS сервера в качестве бэкенда для персистентных томов кластера Kubernetes. После применения роли будет настроен сервер NFS и разрешены соединения к нему с узлов кластера Kubernetes, а на сами узлы будет установлен клиент NFS.

__Роль__: [playbooks/roles/nfs](playbooks/roles/nfs)  
__Конфигурация__:  _inventories/ОКРУЖЕНИЕ/group_vars/nfs.yaml_  
__Пример конфигурации__:  [inventories/dev/group_vars/nfs.yaml](inventories/dev/group_vars/nfs.yaml)

## Ansible роль npfpens_kube_addon

Роль служит для опционального разворачивания наших дополнительных модулей в кластере Kubernetes. Применяется после успешного выполнения Kubespray или же отдельно (см. в разделе "Применение" ниже). В inventory для роли можно описать любую произвольную конфигурацию, для применения следующих сущностей:
- helm чарты, устанавливаемые из сети Интеренет;
- манифесты Kubernetes, устанавливаемые из сети Интеренет;
- манифесты Kubernetes, описанные непосредственно в inventory;
- секреты Kubernetes,  описанные непосредственно в inventory (также могут быть описаны и как манифесты выше).

>**Примечание**  
Полный список устанавливаемых на окружение модулей можно посмотреть в соответствующем inventory. Например для dev также устанавливается секрет для загрузки образов с Gitlab и [Jaeger Operator](https://www.jaegertracing.io/docs/latest/operator/).

__Роль__: [playbooks/roles/npfpens_kube_addon](playbooks/roles/npfpens_kube_addon)  
__Конфигурация__:  _inventories/ОКРУЖЕНИЕ/group_vars/k8s_cluster/npfpens_kube_addon*.yaml_  
__Пример конфигурации__:  [inventories/dev/group_vars/k8s_cluster/npfpens_kube_addon.yaml](inventories/dev/group_vars/k8s_cluster/npfpens_kube_addon.yaml)

# Использование

Данная инструкция предполагает:
1. Доступ к Интернету есть на всех машинах, через прокси сервер.
2. Дистрибутив Rocky Linux 9.
3. Все команды выполняются в директории этого репозитория, если явно не указано иное.
4. Во всех примерах используется окружение (inventory) "dev".

>**Примечание**  
Доступ в Интернет нужен для установки пакетов, скачивания зависимостей и инструментов автоматизации. Если такой доступ отсутствует, то предварительно необходимо разместить все необходимые компоненты и библиотеки в доступном хранилище и внести необходимые правки во все скрипты, указав верные источники и при необходимости убрав шаги по настройке проксирования.

## TL;DR;

Для разворачивания нового окружения, необходимо
- [подготовить узел управления](#подготовка-узла-управления-ansible);
- скопировать одно из имеющихся в inventory окружений под новое окружение и отредактировать его;
- последовательно применить необходимые плейбуки из [списка](#список-playbook).

## Подготовка узла управления Ansible

Узел управления, это машина с которой мы запускаем всю автоматизацию и осуществляем управление инфраструктурой.

### Настройка прокси сервера

Предполагается, что адрес прокси сервера `http://proxy.npfpens.ru:3128`, а локальная сеть находится в домене `.local`. Эти параметры указаны в переменных `MY_PROXY` и `LAN_DOMAIN` соответственно. Для настройки прокси необходимо выполнить следующиеи команды:
```bash
# Set proxy address and local domain name (dot prefixed)
export MY_PROXY="http://proxy.npfpens.ru:3128"
export MY_LAN_DOMAIN=".local,10." # TODO

# Set environment variables
cat <<EOF > $HOME/.bashrc.d/proxy
export http_proxy=$MY_PROXY
export https_proxy=$MY_PROXY
export no_proxy="localhost,127.0.0.1,$MY_LAN_DOMAIN"
export HTTP_PROXY=$MY_PROXY
export HTTPS_PROXY=$MY_PROXY
export NO_PROXY="localhost,127.0.0.1,$MY_LAN_DOMAIN"
EOF
source ~/.bashrc.d/proxy

# Add proxy certificate to trusted
openssl s_client -proxy ${MY_PROXY#*//} -showcerts -connect quay.io:443 < /dev/null | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' | tac | sed -n '1,/-BEGIN CERTIFICATE-/ p' | tac | sudo tee /etc/pki/ca-trust/source/anchors/proxy.pem
sudo update-ca-trust
```

### Установка компонент управления IaC

Далее необходимо установить необходимый инструментарий, который включает:
* epel-release - официальный репозиторий с дополнительными пакетами Rocky Linux
* yq - утилита для автоматизированной модификации конфигурационных yaml файлов
* alien - конвертер пакетов deb в rpm, используется в elasticsearch playbook для получения пакетов
* python3, docker - для установки Ansible и использования инструментария Kubespray
* ansible  - инструмент реализующий подход IaC в управлении инфраструктурой
* необходимые коллекции и роли ansible
```bash
# epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf install -y epel-release

# alien, python, docker
sudo -E dnf install -y alien python3 python3-pip python3-argcomplete docker

# ansible
pip install --trusted-host=pypi.org --trusted-host=files.pythonhosted.org --user ansible ansible-lint

# yq
pushd /tmp &&\
  curl -Lk https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64.tar.gz -O &&\
  tar -xzf /tmp/yq_linux_amd64.tar.gz &&\
  popd &&\
  sudo mv /tmp/yq_linux_amd64 /usr/bin/yq

# ansible collections and roles
ansible-galaxy install -r requirements.yaml
```

### Установка Kubespray

Используемая версия Kubespray указывается в `requirements.yml`, установка производится следующими командами:
```bash
export KUBESPRAY_VERSION=$(yq '.collections[] | select(.name == "*/kubespray").version' requirements.yaml)
docker pull quay.io/kubespray/kubespray:$KUBESPRAY_VERSION
```
Для проверки работоспособности Kubespray можно выполнить следующую команду^
```bash
docker run --rm -it -v "$PWD:/mnt" quay.io/kubespray/kubespray:$KUBESPRAY_VERSION ansible --ask-vault-password -i /mnt/inventories/dev all -m ping
```

### Установка пакетов Python

Для корректной работы всех Ansible playbook необходимо установить дополнительные пакеты Python следующей командой:
```
pip install -r requirements.txt
```

## Список Playbook

> **ВНИМАНИЕ**  
Перед запуском любой playbook необходимо убедиться, что в используемом inventory указаны все необходимые хосты, все переменные имеют верные значения, а в команде запуска указан необходимая среда (inventory)!

### Сервер NFS

[_playbooks/nfs.yaml_](playbooks/nfs.yaml)  
Для работы кластера Kubernetes, необходим NFS сервер, который будет предоставлять персистентное хранилище для рабочих нагрузок. Если его нет, то можно использовать эту роль для его настройки.
```
ansible-playbook --ask-vault-pass playbooks/nfs.yaml -i inventories/dev
```

### Сервер Nexus

[_playbooks/nexus.yaml_](playbooks/nexus.yaml)  
Для создания и обновления кластера Kubernetes, в условиях недоступности Интернета, необходимо внутреннее хранилище артефактов Nexus, которое будет предоставлять все необходимые образы и пакеты для технологических компонентов кластера. Предварительно все нужные артефакты должны быть загружены на Nexus по согласованному процессу.
```
ansible-playbook --ask-vault-pass playbooks/nexus.yaml -i inventories/dev
```

### Elasticsearch

[_playbooks/elasticsearch.yaml_](playbooks/elasticsearch.yaml)  
Если необходим новый кластер Elasticsearch, то данная роль развернёт его. Кроме того, на первом узле кластера (в соответствии с inventory) будет установлена Kibana для управления и просмотра логов.
```
ansible-playbook --ask-vault-pass playbooks/elasticsearch.yaml -i inventories/dev
```

### Kubespray (Kubernetes)

Для корректной работы всех playbook, связанных с управлением кластера Kubernetes, необходимо перед началом работы задать псевдоним для используемой версии Kubespray:
```bash
alias kubespray="docker run --rm -it -v $(pwd):/mnt -v /etc/pki/ca-trust/source/anchors/proxy.pem:/etc/pki/ca-trust/source/anchors/proxy.pem quay.io/kubespray/kubespray:$(yq '.collections[] | select(.name == "*/kubespray").version' requirements.yaml) ansible-playbook --ask-vault-password"
```

#### Kubespray: проверка создания кластера без фактических изменений

[_playbooks/kubespray_check.yaml_](playbooks/kubespray_check.yaml)
```bash
kubespray /mnt/playbooks/kubespray_check.yaml -i /mnt/inventories/dev --become --become-user=root
```

#### Kubespray: удаление кластера

[_playbooks/kubespray_reset.yaml_](playbooks/kubespray_reset.yaml)
```bash
kubespray /mnt/playbooks/kubespray_reset.yaml -i /mnt/inventories/dev --become --become-user=root
```

#### Kubespray: создание кластера

[_playbooks/kubespray_cluster.yaml_](playbooks/kubespray_cluster.yaml)
```bash
kubespray /mnt/playbooks/kubespray_cluster.yaml -i /mnt/inventories/dev --become --become-user=root
```

>**ВНИМАНИЕ**  
Т.к. на момент разработки наш внешний IP адрес попадал под ограничение со стороны [quay.io](https://quay.io) (HTTP 403), то для загрузки образов компонента **cert-manager** использовано "зеркало" Tetrate, настройка вынесена в отдельный файл [inventories/dev/group_vars/k8s_cluster/download.yaml](inventories/dev/group_vars/k8s_cluster/download.yaml)

Для проверки кластера после создания можно использовать шаги описанные в [документации Kubespray](https://github.com/kubernetes-sigs/kubespray/blob/master/docs/setting-up-your-first-cluster.md#smoke-tests).

#### Kubespray: обновление/установка только дополнительных компонент окружения

[_playbooks/kubespray_cluster.yaml_](playbooks/kubespray_cluster.yaml)  
Есть возможность обновить/установить дополнительные компоненты без вызова всего playbook на создание кластера, для этого достаточно выполнить следующую команду:
```
kubespray /mnt/playbooks/kubespray_cluster.yaml -i /mnt/inventories/dev --become --become-user=root --tag addons --skip-tags always
```

#### Kubespray: добавление узлов

[_playbooks/kubespray_scale.yaml_](playbooks/kubespray_scale.yaml)  
После добавления узлов в inventory:
```bash
kubespray /mnt/playbooks/kubespray_scale.yaml -i /mnt/inventories/dev --become --become-user=root
```

#### Kubespray: удаление узлов

[_playbooks/kubespray_remove_node.yaml_](playbooks/kubespray_remove_node.yaml)  
Имена удаляемых узлов необходимо указать через запятую в переменной `node`:
```bash
kubespray /mnt/playbooks/kubespray_remove_node.yaml -i /mnt/inventories/dev --become --become-user=root -e "node=<nodename1>,<nodename2>"
```
После успешного выполнения playbook нужно удалить соотвествующие хосты из inventory.

#### Kubespray: обновление кластера

[_playbooks/kubespray_upgrade_cluster.yaml_](playbooks/kubespray_upgrade_cluster.yaml)  
Осуществляет [обновление Kubernetes](https://github.com/kubernetes-sigs/kubespray/blob/master/docs/upgrades.md):
```bash
kubespray /mnt/playbooks/kubespray_upgrade_cluster.yaml -i /mnt/inventories/dev --become --become-user=root -e kube_version=vX.YY.Z
```
# Linux Update Playbook

## Назначение

Playbook `linux_update.yaml` предназначен для централизованного обновления Linux-серверов с помощью Ansible через GitLab CI/CD.

Поддерживаемые операционные системы:

* Rocky Linux
* CentOS
* RHEL
* Ubuntu
* Debian

## Принцип работы

Playbook выполняет следующие действия:

1. Определяет тип операционной системы целевого сервера.
2. Выполняет обновление пакетов:

   * Для Rocky/CentOS/RHEL используется `dnf`.
   * Для Ubuntu/Debian используется `apt`.
3. Определяет необходимость перезагрузки сервера после обновления.
4. При необходимости выполняет автоматическую перезагрузку.
5. Ожидает восстановления доступности сервера после перезагрузки.

## Безопасность обновлений

Для минимизации рисков обновление выполняется последовательно.

Используется параметр:

```yaml
serial: 1
```

Это означает, что одновременно обновляется только один сервер.

Пример:

```text
server-01
↓
server-02
↓
server-03
```

Следующий сервер начинает обновляться только после полного завершения обработки предыдущего.

## Группы Inventory

Playbook работает с группой:

```yaml
linux_update
```

Состав группы определяется отдельно для каждого окружения.

### DEV

```text
inventories/dev/hosts.yaml
```

Пример:

```yaml
linux_update:
  hosts:
    redis-uat-01.dev.local:
    nginx-in.dev.local:
```

### PROD

```text
inventories/prod/hosts.yaml
```

Пример:

```yaml
linux_update:
  hosts:
    nginx-01.prod.local:
    elastic-1.prod.local:
    elastic-2.prod.local:
    elastic-3.prod.local:
```

## GitLab CI/CD

Для каждого окружения используются отдельные Job.

### DEV

Проверка:

```text
test_linux_update_dev
```

Обновление:

```text
deploy_linux_update_dev
```

### PROD

Проверка:

```text
test_linux_update_prod
```

Обновление:

```text
deploy_linux_update_prod
```

## Проверка обновлений

Перед выполнением обновления рекомендуется запускать проверочную Job:

```text
test_linux_update_dev
```

или

```text
test_linux_update_prod
```

Проверка выполняется в режиме:

```bash
ansible-playbook --check
```

и позволяет оценить результат без внесения изменений в систему.

## Автоматическая перезагрузка

После установки обновлений Playbook автоматически определяет необходимость перезагрузки.

Для Debian/Ubuntu используется:

```text
/var/run/reboot-required
```

Для Rocky/CentOS/RHEL используется:

```bash
needs-restarting -r
```

Если перезагрузка требуется, сервер автоматически перезагружается и Ansible ожидает восстановления SSH-доступности.

## Ограничения

В группу `linux_update` не рекомендуется включать:

* Kubernetes Control Plane Nodes
* Kubernetes Worker Nodes

Для Kubernetes рекомендуется использовать отдельный процесс обновления с применением:

```bash
kubectl cordon
kubectl drain
reboot
kubectl uncordon
```

что позволяет избежать нарушения работы кластера во время обновления узлов.
