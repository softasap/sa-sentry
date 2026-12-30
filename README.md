# sa-sentry

> ## ⛔ DISCONTINUED / OBSOLETE
>
> **This role is considered discontinued by the owner (2026-12-30) and is kept
> for reference only. It is NOT maintained and will NOT be migrated to the
> current Ansible/box-bare toolchain.**
>
> The role deploys the legacy pip-installable, supervisord-managed
> self-hosted Sentry (8.x-era Django application) — an installation model
> that no longer exists upstream:
>
> | Aspect | Evidence (verified live 2026-12-30) |
> |---|---|
> | PyPI `sentry` package | Frozen at 23.7.1 (2023-07-25); **every release yanked** with reason `getsentry/self-hosted#1654` — pip distribution officially abandoned by Sentry |
> | 8.x/9.x/10.x-era wheels (this role's payload) | Python 2.7 (`py27`) only — uninstallable/unrunnable on any supported Python (3.12/3.13); Python 2 EOL since 2020 |
> | `pip install sentry` today | Yanked releases are refused by pip on unconstrained installs; even pinned installs pull a long-dead dependency graph (Django 3.2-era at best, python-dev/python-pip apt packages no longer exist on supported distros) |
> | Distro packages | None — no `sentry` package in Ubuntu/Debian repos (packages.ubuntu.com noble search: empty) |
> | Modern self-hosted Sentry | Distributed **only** as the [getsentry/self-hosted](https://github.com/getsentry/self-hosted) **docker-compose stack** (~88 services: web, worker, kafka/snuba pipeline, redis, postgres, relay, …), bootstrapped via `install.sh` — no pip path remains (no requirements.txt in the repo) |
>
> **Successor path:** a modern rewrite would be a *different role* wiring the
> getsentry/self-hosted docker-compose stack (prerequisites per upstream:
> recent Docker + Compose, ~4 CPU cores / 8 GB RAM minimum for the 20+
> container pipeline), not a port of this pip+supervisord design. Existing
> installs of this role cannot be upgraded in place — the deployment models
> are incompatible.

[![Build Status](https://travis-ci.org/softasap/sa-sentry.svg?branch=master)](https://travis-ci.org/softasap/sa-sentry)

Usage example:

Simple

```YAML

---
- hosts: www

  vars:
    - root_dir: ..


  pre_tasks:
    - debug: msg="Pre tasks section"

  roles:
     - {
         role: "sa-sentry"
       }


  tasks:

    - debug: msg="Tasks section"


```

User precreation

```YAML

my_sentry_users:
  - {
    email: "root@localhost",
    password: "VerySecurePassword",
    role: "superuser" # no-superuser
    }


```

```
  roles:
     - {
         role: "sa-sentry",
         option_sentry_addon_users: true,
         sentry_application_users: "{{my_sentry_users}}"
       }
```


Advanced

```YAML

---
- hosts: www

  vars:
    - root_dir: ..

    - custom_conf_properties:
        - {regexp: "^        'USER':*", line: "        'USER': '{{sentry_database_user}}',"}
        - {regexp: "^SENTRY_PUBLIC =*", line: "SENTRY_PUBLIC = False"}
        - {regexp: "^SENTRY_WEB_HOST =*", line: "SENTRY_WEB_HOST = '{{sentry_bind_to}}'" }
        - {regexp: "^SESSION_COOKIE_SECURE =*", line: "SESSION_COOKIE_SECURE = True" }
        - {regexp: "^SECURE_PROXY_SSL_HEADER =*", line: "SECURE_PROXY_SSL_HEADER = (\"HTTP_X_FORWARDED_PROTOCOL\", \"https\")" }

    - custom_yml_properties:
            - {regexp: "^#?system.secret-key:*", line: "system.secret-key: '{{sentry_secret_key}}'"}

    - custom_certificates_pack:
           - {
                src: "{{role_dir}}/files/nginx/dhparam.pem",
                dest: "/etc/nginx/dhparam.pem",
                remote_src: false
              }



  pre_tasks:
    - debug: msg="Pre tasks section"

  roles:
     - {
         role: "sa-sentry",
         option_create_database: true,
         option_configure_startup: true,
         option_configure_nginx: true,

         sentry_user: sentry,
         sentry_home: "/home/{{sentry_user}}",
         sentry_virtual_env: "/home/{{sentry_user}}/virtual_envs",
         sentry_log_dir: /var/log/sentry,

         sentry_database_name: sentry,
         sentry_database_user: sentry,
         sentry_database_password: sentry,

         sentry_bind_to: "0.0.0.0",


         sentry_conf_properties: "{{custom_conf_properties}}",

         sentry_yml_properties: "{{custom_yml_properties}}",

         sentry_certificates_pack: "{{custom_certificates_pack}}",

         sentry_ssl_key: sentry,
         sentry_ssl_crt: sentry,
         sentry_domain: sentry.softasap.com

       }


  tasks:

    - debug: msg="Tasks section"


```
