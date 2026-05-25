# ansible hw1

## Требования

- Ansible >= 2.10

## Настройка

1. Скопируйте пример конфига:

   ```sh
   cp ansible.example.cfg ansible/ansible.cfg
   ```

2. заполните `ansible/ansible.example.cfg` и переименуйте в `ansible/ansible.cfg`

3. В файле `ansible/inventory.yml` пропишите свои имена хостов и их IP-адреса.

Пример:

   ```yaml
   all:
     hosts:
       deploy-1:
         ansible_host: 1.2.3.4
       worker-1:
         ansible_host: 10.0.0.1
       worker-2:
         ansible_host: 10.0.0.2
       db-1:
         ansible_host: 10.0.0.3
   ```

## Запуск

Перейдите в каталог ansible и выполните:

```sh
ansible-playbook playbook_db.yml
ansible-playbook playbook_deploy_and_worker.yml
```

## Примечания

- Все параметры подключения (ключ, пользователь, inventory) задаются в ansible.cfg
- Для новых серверов добавьте их в inventory.yml
