# Домашнее задание к занятию «Работа с roles» - Петр Петров
Ansible playbook для автоматизированного развертывания инфраструктуры ClickHouse + Vector + LightHouse.

---

## Описание

Данный репозиторий содержит:

- inventory-файлы;
- playbook;
- requirements для roles;
- конфигурацию Ansible.

Инфраструктура разворачивает:

- ClickHouse — колоночную СУБД;
- Vector — систему сбора и отправки логов;
- LightHouse — web UI для ClickHouse;
- Nginx — web сервер для LightHouse.

Проект построен с использованием подхода Infrastructure as Code (IaC) и reusable Ansible roles.

---

## Схема инфраструктуры

```text
+-------------+
| LightHouse  |
|   (Nginx)   |
+------+------+
       |
       v
+-------------+
| ClickHouse  |
+-------------+
       ^
       |
+------+------+
|   Vector    |
+-------------+
