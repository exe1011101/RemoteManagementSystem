# Remote Management System

Прозрачная система удаленного управления компьютерами для образовательных целей.

**Версия:** 1.0  
**Статус:** ✅ Полностью протестирована и готова  
**Язык кода:** Python (English)  
**Дата:** 2026-02-05

---

## 📋 Оглавление

1. [Требования](#требования)
2. [Установка](#установка)
3. [Запуск системы](#запуск-системы)
4. [Архитектура](#архитектура)
5. [API](#api)
6. [Примеры использования](#примеры-использования)
7. [Логирование](#логирование)
8. [Безопасность](#безопасность)
9. [Решение проблем](#решение-проблем)

---

## 🛠️ Требования

**Операционная система:** Windows 10+ (Linux/macOS поддерживаются частично)

**Python версия:** 3.8 или выше

**Необходимые пакеты:**
```
Flask==2.3.0          # Web фреймворк для сервера
requests==2.31.0      # HTTP клиент для подключения
psutil==5.9.0         # Сбор информации о системе
Werkzeug==2.3.0       # WSGI утилиты для Flask
```

---

## 📥 Установка

### Шаг 1: Установка зависимостей

Перейди в папку проекта и установи все необходимые пакеты:

```bash
cd C:\Users\мояпапка\RemoteManagementSystem
pip install -r requirements.txt
```

**Если возникнет ошибка с psutil:**
```bash
pip install psutil --only-binary :all:
```

### Шаг 2: Проверка установки

Убедись, что все пакеты установлены:
```bash
python -c "import flask, requests, psutil; print('OK')"
```

---

## 🚀 Запуск системы

### Вариант 1: Базовый запуск (для тестирования)

**Терминал 1 - Запуск сервера:**
```bash
cd C:\Users\мояпапка\RemoteManagementSystem
python server/server.py
```

Сервер запустится на `http://localhost:5000`

**Терминал 2 - Запуск клиента:**
```bash
cd C:\Users\мояпапка\RemoteManagementSystem
python client/client.py
```

**Терминал 3 - Проверка статуса:**
```bash
# Получить список подключенных клиентов
curl http://127.0.0.1:5000/sessions

# Или через Python
python -c "import requests; print(requests.get('http://127.0.0.1:5000/sessions').json())"
```

### Вариант 2: Установка как приложение Windows

```bash
# Запусти PowerShell от имени Администратора!
cd C:\Users\мояпапка\RemoteManagementSystem\installer
python .\installer.py
```

При запросе введи:
- **Путь к приложению:** `C:\Users\мояпапка\RemoteManagementSystem`
- **Адрес сервера:** `localhost`
- **Порт сервера:** `5000`
- **Согласие:** `yes`

После установки приложение:
- ✅ Появится в "Параметры → Приложения"
- ✅ Будет автоматически запускаться при загрузке
- ✅ Легко удаляется через "Параметры"

---

## 🏗️ Архитектура

### Структура папок

```
RemoteManagementSystem/
├── client/
│   └── client.py              # Клиент (188 строк)
├── server/
│   ├── server.py              # Сервер (217 строк)
│   ├── data/                  # SQLite база данных (auto)
│   └── logs/                  # Логи сервера (auto)
├── installer/
│   └── installer.py           # Windows установщик (273 строк)
├── requirements.txt           # Зависимости
└── README.md                  # Этот файл
```

**Всего кода:** 678 строк

### Компоненты системы

#### 🖥️ Клиент (client.py)

Работает на целевом компьютере и:

1. **Собирает информацию о системе:**
   - Имя компьютера (`hostname`)
   - Имя пользователя (`username`)
   - Версия ОС (Windows, Linux, macOS)
   - Архитектура процессора (x86, x64, ARM)
   - Количество ядер CPU
   - Объем RAM в GB
   - Информация о дисках (объем и свободное место)
   - Список запущенных процессов (PID и имя)

2. **Подключается к серверу:**
   - Отправляет информацию на сервер
   - Ждет команды от администратора
   - Переподключается каждые 60 секунд

3. **Выполняет команды:**
   - Запускает Python скрипты
   - Запускает исполняемые файлы (.exe)
   - Логирует все операции

4. **Логирует все действия:**
   - Файл: `%APPDATA%\RemoteManagement\logs\client_YYYYMMDD.log`
   - Консоль: видны все операции в реальном времени

#### 🌐 Сервер (server.py)

REST API на Flask для управления клиентами:

1. **Получает информацию от клиентов**
   - Сохраняет данные в SQLite
   - Отслеживает время подключения

2. **Предоставляет API endpoints**
   - Управление сессиями
   - Отправка команд
   - Получение статуса

3. **Логирует все запросы**
   - Файл: `server/logs/server_YYYYMMDD.log`
   - Консоль: видны все события

#### 📦 Установщик (installer.py)

Windows установщик с прозрачностью:

1. **Диалог согласия пользователя**
   - Показывает что собирается приложение
   - Требует явного согласия

2. **Установка в Program Files**
   - `C:\Program Files\RemoteManagement\`

3. **Регистрация в Windows**
   - Видно в "Параметры → Приложения"
   - Можно удалить как обычное приложение

4. **Создание автозагрузки**
   - Файл в Startup папке
   - Легко удаляется

---

## 🔌 API

### 1. Регистрация клиента

```
POST /register
Content-Type: application/json
```

Автоматически вызывается при старте клиента.

**Отправляет:**
```json
{
  "user_id": "DESKTOP-XYZ_admin",
  "hostname": "DESKTOP-XYZ",
  "username": "admin",
  "os": "Windows",
  "os_version": "10",
  "cpu_count": 8,
  "memory_gb": 16.0,
  "disk_info": {...},
  "running_processes": [...]
}
```

**Получает:**
```json
{
  "status": "success",
  "message": "Connected",
  "command": null
}
```

### 2. Получить все сессии

```bash
curl http://localhost:5000/sessions
```

**Ответ:**
```json
[
  {
    "user_id": "DESKTOP-XYZ_admin",
    "hostname": "DESKTOP-XYZ",
    "os": "Windows",
    "memory_gb": 16.0,
    "connected_at": "2026-02-05T19:55:00"
  }
]
```

### 3. Получить информацию о клиенте

```bash
curl http://localhost:5000/sessions/DESKTOP-XYZ_admin
```

**Ответ:**
```json
{
  "user_id": "DESKTOP-XYZ_admin",
  "hostname": "DESKTOP-XYZ",
  "username": "admin",
  "os": "Windows",
  "os_version": "10",
  "cpu_count": 8,
  "memory_gb": 16.0,
  "disk_info": {...},
  "running_processes": [...],
  "connected_at": "2026-02-05T19:55:00",
  "last_seen": "2026-02-05T19:56:00"
}
```

### 4. Отправить команду клиенту

```bash
curl -X POST http://localhost:5000/send-command/DESKTOP-XYZ_admin \
  -H "Content-Type: application/json" \
  -d '{
    "type": "run_script",
    "description": "Выполнить Python код",
    "script_name": "test.py",
    "script_content": "print(\"Hello from server\")"
  }'
```

---

## 💡 Примеры использования

### Пример 1: Проверить все подключенные компьютеры

```python
import requests

# Получить список всех клиентов
response = requests.get('http://localhost:5000/sessions')
clients = response.json()

print(f"Подключено компьютеров: {len(clients)}")
for client in clients:
    print(f"  - {client['hostname']} ({client['os']})")
```

### Пример 2: Получить информацию о конкретном компьютере

```python
import requests

user_id = "DESKTOP-ABC_user"
response = requests.get(f'http://localhost:5000/sessions/{user_id}')
info = response.json()

print(f"Имя: {info['hostname']}")
print(f"Пользователь: {info['username']}")
print(f"ОС: {info['os']} {info['os_version']}")
print(f"CPU ядер: {info['cpu_count']}")
print(f"RAM: {info['memory_gb']} GB")
print(f"Процессов: {len(info['running_processes'])}")
```

### Пример 3: Отправить команду на выполнение

```python
import requests
import json

user_id = "DESKTOP-ABC_user"

command = {
    "type": "run_script",
    "description": "Выполнить код",
    "script_name": "test.py",
    "script_content": "import os; print(os.listdir('.'))"
}

response = requests.post(
    f'http://localhost:5000/send-command/{user_id}',
    json=command
)

print(response.json())
```

---

## 📝 Логирование

### Где находятся логи?

**Сервер:**
```
C:\Users\мояпапка\RemoteManagementSystem\server\logs\server_YYYYMMDD.log
```

**Клиент:**
```
C:\Users\мояпапка\AppData\Roaming\RemoteManagement\logs\client_YYYYMMDD.log
```

### Что логируется?

**Сервер:**
- Запуск и остановка
- Подключения клиентов
- API запросы
- Ошибки

**Клиент:**
- Инициализация
- Сбор информации о системе
- Подключение к серверу
- Полученные команды
- Ошибки

### Примеры логов

**client.log:**
```
2026-02-05 19:55:28,456 - INFO - Client initialized. Server: localhost:5000
2026-02-05 19:55:28,456 - INFO - Collecting system information...
2026-02-05 19:55:28,957 - INFO - Info gathered: Windows, 15.37GB RAM
2026-02-05 19:55:28,957 - INFO - Found 246 processes
2026-02-05 19:55:28,958 - INFO - Connecting to localhost:5000...
2026-02-05 19:55:29,015 - INFO - Connected to server
```

**server.log:**
```
2026-02-05 19:55:28,456 - INFO - SERVER STARTED
2026-02-05 19:55:29,015 - WARNING - New client connection: DESKTOP-XYZ_admin
2026-02-05 19:55:29,015 - INFO - Sessions list: 1 connected
```

---

## 🔒 Безопасность

### Реализованные меры защиты

✅ **SQL инъекция защита**
- Все SQL запросы используют параметризованные запросы
- Невозможно внедрить вредоносный SQL код

✅ **Явное согласие пользователя**
- Установщик показывает диалог согласия
- Требует явного подтверждения перед установкой
- Перечисляет все собираемые данные

✅ **Прозрачное логирование**
- Все операции логируются в файлы
- Пользователь может проверить логи в любое время
- Видна вся активность приложения

✅ **Windows регистрация**
- Приложение видно в "Параметры → Приложения"
- Можно удалить как обычное приложение
- Нет скрытых процессов

✅ **Полная прозрачность**
- Исходный код открыт
- Нет обфускации или шифрования
- Нет защиты от антивируса

---

## 🔧 Решение проблем

### Проблема 1: PermissionError при установке

**Ошибка:**
```
PermissionError: [WinError 5] Отказано в доступе
```

**Решение:**
1. Закрой все PowerShell окна
2. Нажми `Win + X`
3. Выбери "Windows PowerShell (Admin)" или "Terminal (Admin)"
4. Согласись на запрос прав доступа
5. Повтори установку

### Проблема 2: Server не запускается

**Ошибка:**
```
Address already in use
```

**Решение:**
1. Порт 5000 уже занят другим приложением
2. Убедись, что старый сервер закрыт
3. Или измени порт в коде (строка `app.run(host='0.0.0.0', port=5000)`)

### Проблема 3: psutil не устанавливается

**Ошибка:**
```
error: Microsoft Visual C++ 14.0 or greater is required
```

**Решение:**
```bash
pip install psutil --only-binary :all:
```

### Проблема 4: Клиент не подключается к серверу

**Проверка:**
1. Убедись, что сервер запущен на `localhost:5000`
2. Проверь брандмауэр Windows (откройте порт 5000)
3. Проверь логи клиента в `%APPDATA%\RemoteManagement\logs\`

---

## 📊 Статистика проекта

```
Всего кода:           678 строк
Размер кода:          28 KB (без зависимостей)
Компонентов:          3 (Client, Server, Installer)
API endpoints:        4
Собираемые данные:    10+ параметров
Язык:                 Python (English)
Статус:               Production Ready
```

---

## 🎓 Для преподавателя

Эта система разработана в образовательных целях и демонстрирует:

✅ Клиент-серверную архитектуру  
✅ REST API с использованием Flask  
✅ Работу с базами данных (SQLite)  
✅ Многопроцессное программирование  
✅ Работу с системной информацией (psutil)  
✅ Логирование и мониторинг  
✅ Безопасность и защиту от инъекций  
✅ Windows интеграцию (реестр, AppData)  

Весь код открыт для проверки и содержит подробные комментарии.

---

## 📞 Поддержка

Все вопросы можно решить просмотром:
1. Логов в папке `logs/`
2. Исходного кода в Python файлах
3. Документации в этом файле

---

**Последнее обновление:** 2026-02-05  
**Версия:** 1.0  
**Статус:** ✅ Готово к сдаче
