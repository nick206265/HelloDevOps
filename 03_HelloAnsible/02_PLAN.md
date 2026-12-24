# План работы

## 1. Начальные условия

До начала работы у нас:

 - Должны быть 2 ВМ: с Almalinux10 (вместо Centos7) и Debian12.
 - Обе ВМ подключены к сети через bridged adapter.
 - Пользователь должен быть внесен в группу ```sudo```(Debian12)/```wheel```(Almalinux10) - нужно устанавливать пакеты, менять конфиги, управлять службами и firewall.
 - Обе ВМ с установленным ssh.
 - На машинах должны быть открыты порты 80 и 8080 для серверов и 22 для подключения по ssh (имеется в виду firewall/SElinux/AppArmor ?)
 - Машина с Ansible должна быть подключена к обеим машинам по ssh-ключам.

Сам Ansible можно поставить как на Ubuntu-хост так и на любую из 2х ВМ (или даже завести ещё одну (3ю) ВМ специально для Ansible).
Лучше поставим на хост, это:
 - разделяет ответственность упраляющей машины от управляемых (если "ляжет" одна из ВМ управление Ansible всё ещё работает);
 - минимизирует затраты ресурсов (по сравнению  с вариантом ставить на 3ю ВМ);
 - упрощает схему всей задачи.


## 2. Что будет установлено на каждую машину

### Ubuntu host — управляющий узел (Control node)


Отсюда будем запускать команды Ansible - выполняться они будут удалённо по ssh.

Вручную ставим:

    Ansible
    ssh client (уже есть)
    Ansible-проект (playbooks, inventory, roles and templates)

(playbooks, inventory, roles and templates) - расписать что это такое каждый

### Debian 12 — управляемый узел (Managed node)

Ansible настроит:

    Apache (apache2)
    Nginx (nginx)
    Apache слушает 8080
    Apache конфиг и вебсайт
    Nginx reverse proxy и балансировку нагрузки
    Services enabled and started (какие?)

### AlmaLinux 10 — управляемый узел (Managed node)

Ansible настроит:

    Apache (httpd)
    Nginx (nginx)
    Apache слушает 8080
    Apache конфиг и вебсайт
    Nginx reverse proxy и балансировку нагрузки
    SELinux
    Firewalld rules
    Services enabled and started (какие?)


What is actually installed on managed nodes?


However, managed nodes generally need:

    ssh server (sshd)
    Python 3 - really needed??? why?? maybe not?
    A user account with appropriate sudo privileges (only on Debian or both? why?)

Ansible uses Python on the managed machines to execute most of its modules. --- is there any options??

## 3. Что происходит при исполнении playbook?

Например, в результате:

```bash
ansible-playbook site.yml
```

Произойдёт примерно следующее:

 - Ansible на Ubuntu проситает inventory и playbook.
 - Ansible подсоединится к Debian12 по ssh.
 - Ansible установит Apache и Nginx, создаст нужные конфиги и запустит сервисы (в Debian они разве не по умолчанию запускаются?).
 - Ansible подсоединится к AlmaLinux по ssh.
 - Ansible создаст нужные конфиги для AlmaLinux (а установка/запуск сервисов).
 - Ansible выведет на экран отчёт об успешных/неуспешных операциях.

При необходимости внесения изменений в playbook и перезапуске ansible-playbook на управляемые машины будут внесены только новые изменения.
