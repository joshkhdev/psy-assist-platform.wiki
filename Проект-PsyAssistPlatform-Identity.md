#Структура

## Core

### Application

Библиотека общий компонентов

### Domain

Содержит доменные модели

## DatabaseProxyService

WebApi проект с контроллером, для работы с базой данных на одной физической машине. Запускается на виртуальной машине. База данных может быть как на локальной машине, так и в кластере.

## Infrastructure

Проект для работы с базой данных клиентов и ролей с использованием Entity Framework Core.

## Presentation

### WebApi

Классическая реализация IdentityServer4 с базой данный Пользователей и Ролей, с использование ASP.Net Core Identity

### IdentityService

WebApi проект с реализацией IdentityServer4.
Не содержит базу данных пользователей и ролей. Обращается к ней через API DatabaseProxyService.
Создан для запуска в контейнере

# Схема рабочего проекта на базе сервисов Cloud.ru
![image](https://github.com/user-attachments/assets/9dace752-2ff6-4e41-b844-d2edf2030190)



