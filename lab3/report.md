# Отчет по выполнению лаборатной работы #3 - Ansible + Caddy

Выполнил - Поляков Александр (@Sandrolek), K3339

## Настройка по гайду

Работа выполнялась на выделенной VM от `Selectel`

1. Установка и базовая конфгируция Ansible

Проверка конфигов

![1](images/1.png)

Выполнение команды с тестовой записью файла

![2](images/2.png)

2. Деплой `Caddy`

Создаем все необходимые файлы конфигурации и заполняем их

![3](images/3.png)

Запускаем плейбук и проверяем, все ли корректно установилось

![4](images/4.png)

3. Базовая Настройка `Caddy`

Настройка домена

![5](images/5.png)

Домен работает!

![6](images/6.png)

4. Добавление шаблона и настройка логов `Caddy`

Добавим шаблон Jinja2 и два новых стейджа в плейбук, проверим, работает ли самоподписанный серт

Поменял путь до лога на `/var/log/caddy/cadde_access.log`, так как если пытать в `/var/log/*`, то сервис `Caddy` не релоадиться, ошибка прав на запись в эту директорию.

![7](images/7.png)

Применим плейбук и увидим, что Caddyfile собрался по нашему шаблону, переменные были включены в него корректно

Сайт открывается по https без варнингов

![8](images/8.png)

![9](images/9.png)

## Задание

### Плейбук для управления циклом жизни файла

**Конфиг** `~/lab3/file_management.yml`

```yml
---
- name: file_life
  hosts: my_servers
  connection: local

  vars:
    test_file: "{{ lookup('env', 'HOME') }}/test.txt"

  tasks:
    - name: Create test.txt
      ansible.builtin.copy:
        dest: "{{ test_file }}"
        content: "Test text OLD\n"
        mode: "0644"

    - name: Check file
      ansible.builtin.stat:
        path: "{{ test_file }}"
      register: test_stat_old

    - name: Save file content
      ansible.builtin.command: cat "{{ test_file }}"
      register: cat_old
      changed_when: false

    - name: Show file content
      ansible.builtin.debug:
        msg: "File content: {{ cat_old.stdout }}"

    - name: Update file
      ansible.builtin.copy:
        dest: "{{ test_file }}"
        content: "Test text NEW\n"
        mode: "0644"

    - name: Save file content
      ansible.builtin.command: cat "{{ test_file }}"
      register: cat_new
      changed_when: false

    - name: Show file content
      ansible.builtin.debug:
        msg: "File content: {{ cat_new.stdout }}"

    - name: Delete file
      ansible.builtin.file:
        path: "{{ test_file }}"
        state: absent

    - name: Check file
      ansible.builtin.stat:
        path: "{{ test_file }}"
      register: test_stat_deleted

    - name: Assert file is absent
      ansible.builtin.assert:
        that:
          - not test_stat_deleted.stat.exists
        fail_msg: "File {{ test_file }} have not been deleted!"
```

> Используем ansible.builtin утилиты. В принципе, их названия говорят сами за себя).

**Запуск плейбука**

![10](images/10.png)

### Доп. настройка `Caddy`

#### Конфиги

Обновим конфиги - добавим шаблон для index.html, добавим в `Caddyfile` настройки хедеров.

- `roles/caddy_deploy/templates/index.html.j2`

> Добавим `index.html` шаблоном, используем часть переменных в нем

```html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>{{ domain_name }}</title>
</head>
<body>
  <h1>Hello world 👋</h1>
  <p>Served by Caddy for <b>{{ domain_name }}</b></p>
</body>
</html>
```

- `roles/caddy_deploy/vars/main.yml`

> Добавим переменную `web_root`, чтобы в `Caddyfile` подключить место хранения `index.html`

```yml
---
# vars file for caddy_deploy

domain_name: sre-itmo-team4.duckdns.org

log:
  file: /var/log/caddy/caddy_access.log
  level: "INFO"

web_root: /usr/share/caddy
```

- `roles/caddy_deploy/templates/Caddyfile.j2`

> Добавим компрессию ответов (нашел такой бестпрактис просто), healthcheck, хедеры, кэширования ассетов и непосредственно подключение `index.html`

```
{{ domain_name }} {

        # компрессия ответов
        encode zstd gzip

        # healthcheck
        respond /health "ok" 200

        # security headers
        header {
                -Server
                Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
                X-Content-Type-Options "nosniff"
                X-Frame-Options "DENY"
                Referrer-Policy "no-referrer-when-downgrade"
                Permissions-Policy "geolocation=(), microphone=(), camera=()"
        }

        # кэширование “тяжёлой” статики (css/js/images/fonts)
        @assets path_regexp assets \.(css|js|png|jpg|jpeg|gif|svg|ico|woff|woff2)$
        header @assets Cache-Control "public, max-age=604800, immutable"

        # раздача статических файлов
        root * {{ web_root | default("/usr/share/caddy") }}
        file_server

        log {
                output file {{ log.file }}
                format json
                level {{ log.level }}
        }
}
```

- `roles/caddy_deploy/tasks/main.yml`

Покажу только обновленную часть

> Создаем файл `index.html` из шаблона в нужной директории

```yml
---
# tasks file for caddy_deploy

...

- name: Install Caddy webserver
  apt:
    name: caddy
    update_cache: yes
    state: present

- name: Deploy custom index.html
  template:
    src: templates/index.html.j2
    dest: "{{ web_root }}/index.html"
    owner: caddy
    group: caddy
    mode: "0644"

- name: Create config file
  template:
    src: templates/Caddyfile.j2
    dest: /etc/caddy/Caddyfile

- name: Reload with new config
  service:
    name: caddy
    state: reloaded
```

#### Запуск плейбука и финальный результат

![11](images/11.png)

![12](images/12.png)