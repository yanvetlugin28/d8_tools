## Part 1. Удаленное конфигурирование узла через Ansible

В этой главе тебе предстоит осуществить удаленную настройку узла для разворачивания мультисервисного приложения.

Задание

#### 1. Создать с помощью Vagrant три машины: manager, node01, node02. Не устанавливать с помощью shell-скриптов docker при создании машин на Vagrant! Прокинуть порты node01 на локальную машину для доступа к пока еще не развернутому микросервисному приложению.

![alt text](<../misc/images/Part 1.1..png>)

#### 2. Подготовить manager как рабочую станцию для удаленного конфигурирования (помощь по Ansible в материалах).

Зайти на manager. 
- C помощью команды <vagrant up> создаем три ВМ. 
- С помощью команды <vagrant ssh manager> заходим на виртуальную машину manager

На manager проверить подключение к node01 через ssh по приватной сети.
- C помощью команды "ssh vagrant@192.168.58.21" проверяю подключение к node01 через ssh

![alt text](<../misc/images/Part 1.2.1.png>)

Сгенерировать ssh-ключ для подключения к node01 из manager (без passphrase).
- C помощью команды <ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa> генерируем ssh ключи. Проверяем что они создались. 

![alt text](<../misc/images/Part 1.2.2.png>)

- Затем с помощью команды <ssh-copy-id vagrant@192.168.58.21> коппируем ssh ключ manger на node01

Скопировать на manager docker-compose файл и исходный код микросервисов. (Используй проект из папки src и docker-compose файл из предыдущей главы. Помощь по ssh в материалах.)
- Скопировал исходный код микросервисов и кофигурационный файл docker-compose.yml с локальной машины на ВМ manager в папку app следующими командами: 
<scp -r ../d07/src/services vagrant@192.168.58.20:~/app>
<scp ../d07/docker-compose.yaml vagrant@192.168.58.20:~/app>

Установить Ansible на менеджер и создать папку ansible, в которой создать inventory-файл.
Использовать модуль ping для проверки подключения через Ansible.
Результат выполнения модуля поместить в отчет.

![alt text](<../misc/images/Part 1.2.4.png>)

#### 3. Написать первый плейбук для Ansible, который выполняет apt update, устанавливает docker, docker-compose, копирует compose-файл из manager'а и разворачивает микросервисное приложение.

![alt text](<../misc/images/Part 1.3.1.png>)

![alt text](<../misc/images/Part 1.3.2.png>)

- проверка запущенных сервисов на node01 и node02.


#### 4. Прогнать заготовленные тесты через postman и удостовериться, что все они проходят успешно. В отчете отобразить результаты тестирования.

![alt text](<../misc/images/Part 1.4.png>)

#### 5. Сформировать три роли:

роль application выполняет развертывание микросервисного приложения при помощи docker-compose;
apache устанавливает и запускает стандартный apache сервер;
postgres устанавливает и запускает postgres, создает базу данных с произвольной таблицей и добавляет в нее три произвольные записи.
Назначить первую роль node01 и вторые две роли node02, проверить postman-тестами работоспособность микросервисного приложения, удостовериться в доступности postgres и apache-сервера. Для Apache веб-страница должна открыться в браузере. Что касается PostgreSQL, необходимо подключиться с локальной машины и отобразить содержимое ранее созданной таблицы с данными.

![alt text](<../misc/images/Part 1.5.1.png>)

![alt text](<../misc/images/Part 1.5.2.png>)

- сборка playbook01 и проверка запущенных сервисов 

![alt text](<../misc/images/Part 1.5.5.png>)

- тесты postman

![alt text](<../misc/images/Part 1.5.3.png>)

- вывод в браузере 

![alt text](<../misc/images/Part 1.5.4.png>)

- вывод таблицы node02 c менеджера

![alt text](../misc/images/mem.png)



## Part 2. Service Discovery

Теперь перейдем к обнаружению сервисов. В этой главе тебе предстоит сымитировать два удаленных сервиса — api и БД, и осуществить между ними подключение через Service Discovery с использованием Consul.

Задание

#### 1. Написать два конфигурационных файла для consul (информация по consul в материалах):

consul_server.hcl:
настроить агент как сервер;
указать в advertise_addr интерфейс, направленный во внутреннюю сеть Vagrant;
consul_client.hcl:
настроить агент как клиент;
указать в advertise_addr интерфейс, направленный во внутреннюю сеть Vagrant.

#### 2. Создать с помощью Vagrant четыре машины: consul_server, api, manager и db.

Прокинуть порт 8082 с api на локальную машину для доступа к пока еще не развернутому api.
Прокинуть порт 8500 с consul_server для доступа к ui consul.

#### 3. Написать плейбук для ansible и четыре роли:

install_consul_server, которая:
работает с consul_server;
копирует consul_server.hcl;
устанавливает consul и необходимые для consul зависимости;
запускает сервис consul;
install_consul_client, которая:
работает с api и db;
копирует consul_client.hcl;
устанавливает consul, envoy и необходимые для consul зависимости;
запускает сервис consul и consul-envoy;
install_db, которая:
работает с db;
устанавливает postgres и запускает его;
создает базу данных hotels_db;
install_hotels_service, которая:
работает с api;
копирует исходный код сервиса;
устанавливает openjdk-8-jdk;
создает глобальные переменные окружения:
POSTGRES_HOST="127.0.0.1";
POSTGRES_PORT="5432";
POSTGRES_DB="hotels_db";
POSTGRES_USER="<имя пользователя>";
POSTGRES_PASSWORD="<пароль пользователя>";
запускает собранный jar-файл командой java -jar <путь до hotel-service>/hotel-service/target/<имя jar-файла>.jar.

![alt text](<../misc/images/Part 3.3.1.png>)

- Вывод команды ansible-playbook -i inventory site.yml(успешный запуск сервиса)

![alt text](<../misc/images/Part 3.3.2.png>)

- Проверка работоспособности приложения

Также я зашёл в веб версию консула. Вывод на веб-странице подтверждает, что всё прошло успешно.

![alt text](<../misc/images/Part 3.3.3.png>)

![alt text](<../misc/images/Part 3.3.4.png>)

- api сервис.

![alt text](<../misc/images/Part 3.3.5.png>)

- db сервис

#### 4. Проверить работоспособность CRUD-операций над сервисом отелей. В отчете отобразить результаты тестирования.

Доступность сервиса по `http://localhost:8082`.

![alt text](<../misc/images/Part 3.4.3.png>)

Для проверки CRUD-операций я ввёл следующие команды:

- Для C - Create:
  ```
  curl -i -X POST -H "Content-Type: application/json" \
  -d '{
    "hotelUid": "f1d8615a-bf8d-11eb-8529-0242ac130009",
    "name": "Ansible Success Hotel",
    "address": "Redmond St 5",
    "city": "Moscow",
    "rooms": 10,
    "cost": 5000
  }' \
  http://localhost:8082/hotels
  ```

![alt text](<../misc/images/Part 3.4.2.png>)


- Для R - Read:
  ```curl -i http://localhost:8082/hotels```

![alt text](<../misc/images/Part 3.4.1.png>)

- Для U - Update:
  ```
  curl -i -X PATCH -H "Content-Type: application/json" \
  -d '{"cost": 9999}' \
  http://localhost:8082/hotels/1
  ```

  ![alt text](<../misc/images/Part 3.4.4.png>)

- Для D - Delete:
  ```curl -i -X DELETE http://localhost:8082/hotels/1```

![alt text](<../misc/images/Part 3.4.5.png>)

