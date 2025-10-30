# Домашнее задание к занятию "`«Система мониторинга Zabbix»`" - `Ефимов Вячеслав`


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в чате учебной группы и/или в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1


1.[Админка](https://github.com/IthnHuitn/Zabbix-HW1/blob/main/zabbix1-1.png)
2.# Обновление пакетов
sudo apt update

# Установка PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Запуск и включение автоматического запуска PostgreSQL
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Установка зависимостей
sudo apt install -y wget curl gnupg2

# Добавление репозитория Zabbix
wget https://repo.zabbix.com/zabbix/6.4/debian/pool/main/z/zabbix-release/zabbix-release_6.4-1+debian11_all.deb
sudo dpkg -i zabbix-release_6.4-1+debian11_all.deb
sudo apt update

# Установка Zabbix Server, Frontend и Agent
sudo apt install -y zabbix-server-pgsql zabbix-frontend-php php7.4-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent

# Переключение на пользователя postgres
sudo -u postgres psql

# В интерфейсе PostgreSQL выполняем:
create user zabbix with password 'password123';
create database zabbix owner zabbix;
\q

# Импорт начальной схемы
sudo zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix


### Задание 2

`Приведите ответ в свободной форме........`

1. [Hosts](https://github.com/IthnHuitn/Zabbix-HW1/blob/main/zabbix2-1.png)
2. [zabbix agent1](https://github.com/IthnHuitn/Zabbix-HW1/blob/main/zabbix2-2.png)
3. [zabbix agent2](https://github.com/IthnHuitn/Zabbix-HW1/blob/main/zabbix2-3.png)
4. [Latest Data](https://github.com/IthnHuitn/Zabbix-HW1/blob/main/zabbix2-4.png)


5. # Находим конфиг
root@vm3:/home/evilmc# find / -name zabbix_agentd.conf
/etc/zabbix/zabbix_agentd.conf

# Находим IP-адрес Zabbix.Server в логе
root@vm3:/home/evilmc# tail -f /var/log/zabbix/zabbix_agentd.log 

# Прописываем в конфиг IP-адрес Zabbix.Server
root@vm3:/home/evilmc# nano /etc/zabbix/zabbix_agentd.conf

# Перезапускем Zabbix.Agent
evilmc@vm3:~$ sudo systemctl restart zabbix-agent

# Проверяем работоспособность Zabbix.Agent
evilmc@vm3:~$ sudo systemctl status zabbix-agent


