# ashqua-v3beta-poc

[![C++](https://img.shields.io/badge/C++-20-blue?style=flat-square&logo=c%2B%2B)](https://isocpp.org/)
[![MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
![status](https://img.shields.io/badge/status-proof_of_concept-orange?style=flat-square)

Security Research PoC для дейтинг-сервиса ashqua v3 (Telegram Mini App, бета-версия)

## Описание

Исследование безопасности API сервиса app.ashqua.ru v3. Найденные уязвимости и PoC-эксплойты для их демонстрации.

## Найденные уязвимости

### 1. Неограниченный доступ к медиафайлам (IDOR)

- **Эндпоинт**: `https://attachments.ashqua.ru/{uuid}.jpg`
- **Тип**: Insecure Direct Object Reference
- **CVSS**: 6.5 (Medium)
- **Описание**: В бета-версии доступ к файлам осуществляется по прямой ссылке без проверки авторизации или прав доступа. Любой пользователь с ссылкой на файл может получить к нему доступ. Отсутствует механизм, ограничивающий доступ только владельцем ресурса.
- **Особенности**:
  - Нет проверки ownership
  - Файлы доступны без токена
  - Ссылки работают после удаления файлов

### 2. Test-Token Endpoint (Проблема аутентификации)

- **Эндпоинт**: `GET https://api.ashqua.ru/auth/test-token`
- **Тип**: Authentication Bypass / Information Disclosure
- **CVSS**: 7.5 (High)
- **Описание**: В бета-версии эндпоинт возвращает JWT-токен пользователя на основе значения в заголовке `x-test-token: test:{user_id}`.
- **Особенности**:
  - Endpoint доступен без авторизации
  - Возможен парсинг данных пользователей (id, telegram, token, location, etc..) напрямую

### 3. Mass Token Harvesting (get_jwt.cpp) - PoC

- **Тип**: Эксплуатация уязвимости #2
- **Описание**: PoC-скрипт для массового сбора JWT-токенов или иных данных путем сканирования диапазона ID пользователей.

### 4. Mass Profile Manipulation (bulk_edit.cpp) - PoC

- **Тип**: Privilege Escalation / Mass Account Takeover
- **Описание**: PoC-скрипт для массового редактирования профилей пользователей с использованием полученных токенов.

## Сборка

### Требования

- Windows 10+
- Компилятор C++ (Clang или MSVC)
- Windows SDK

### Компиляция

**Clang:**
```powershell
clang.exe get_jwt.cpp -o get_jwt.exe
clang.exe bulk_edit.cpp -o bulk_edit.exe
```

**MSVC:**
```powershell
cl.exe /EHsc get_jwt.cpp /Fe:get_jwt.exe
cl.exe /EHsc bulk_edit.cpp /Fe:bulk_edit.exe
```

## Использование

### get_jwt.cpp - Сбор токенов

```powershell
# Сканирование диапазона ID (по умолчанию 25000-30000)
get_jwt.exe

# Сканирование кастомного диапазона
get_jwt.exe 10000 50000
```

Результаты сохраняются в `harvested_tokens.txt`.

### bulk_edit.cpp - Массовое редактирование профилей

```powershell
# Запуск (требуется файл harvested_tokens.txt)
bulk_edit.exe
```

Результаты сохраняются в `edit_results.txt`.

## Лицензия

MIT License - подробности в файле [LICENSE](LICENSE)

## Контакты

[Telegram](https://t.me/its_unknow)
