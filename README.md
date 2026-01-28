
# Telegram AI Bot

## Описание

Это **эволюция одного Telegram-бота**, разработанного на **Aiogram** с использованием **OpenAI API**.  
Бот развивался через несколько этапов и теперь включает:

1. **Обработка голосовых сообщений**
   - Приём голосовых сообщений.
   - Конвертация аудио в текст через OpenAI Whisper.
   - Генерация ответов через OpenAI Assistant API.
   - Озвучивание ответов с помощью TTS.

2. **Определение ключевых ценностей пользователя**
   - Выявление ценностей на основе сообщений.
   - Валидация через OpenAI Completions API.
   - Асинхронная запись в PostgreSQL.

3. **Определение настроения по фото**
   - Анализ эмоций по фотографиям через OpenAI Vision API.
   - События аналитики отправляются в Amplitude в отдельном потоке.

4. **Поиск ответов в документе**
   - Подключение `.docx` файла с информацией .
   - Поиск ответа через OpenAI vector_store.
   - Управление состояниями пользователей через RedisStorage.

5. **Docker и деплой**
   - Проект готов для деплоя через Docker и docker-compose.
   - Лёгкий деплой на Railway.

---

## Установка и запуск

### 1. Клонируем репозиторий
```bash
git clone https://github.com/Margo-by/test_telegram_bot.git
cd test_telegram_bot
````

### 2. Виртуальное окружение и зависимости

```bash
python -m venv venv
source venv/bin/activate      # Linux/macOS
venv\Scripts\activate         # Windows
pip install -r requirements.txt
```

### 3. Переменные окружения

Создайте `.env` с ключами:

```
TELEGRAM_BOT_TOKEN=<токен бота>
OPENAI_API_KEY=<API ключ OpenAI>
DATABASE_URL=<PostgreSQL>
REDIS_URL=<Redis>
AMPLITUDE_API_KEY=<ключ Amplitude>
```


### 4. Запуск

```bash
python bot.py
```

---

## Структура проекта

```
.
├─ alembic/                   # миграции базы данных
├─ amplitude_client.py        # аналитика Amplitude
├─ anxiety.docx               # документ с информацией
├─ bot.py                     # основной код бота
├─ config.py                  # PydanticSettings
├─ database.py                # подключение к БД
├─ Dockerfile
├─ docker-compose.yml
├─ models.py                  # модели БД
├─ openai_client.py           # асинхронный клиент OpenAI
├─ README.md
├─ requirements.txt
├─ some_utils.py              # вспомогательные функции
└─ temp.py
```

---

## Особенности реализации

* Асинхронный клиент OpenAI для неблокирующей работы.
* Уникальные имена аудиофайлов через `uuid`.
* Логика с БД и API вынесена в отдельные функции.
* Redis для хранения состояния пользователей.
* Документ `.docx` используется для поиска ответов по тексту.

---

## Эволюция проекта

* Начало: базовый бот с текстом и аудио.
* Добавление TTS и распознавания голоса.
* Функция определения ценностей пользователя.
* Анализ фото и аналитика Amplitude.
* Поиск по документу и Redis FSM.
* Подготовка Docker и финальный README.

---

## Технологии

* Python 3.11+
* Aiogram 3.x
* OpenAI API (Whisper, Assistant, TTS, Vision)
* PostgreSQL (асинхронный)
* Redis
* Docker / docker-compose
* Amplitude API