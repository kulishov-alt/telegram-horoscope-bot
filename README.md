# 🌙 Telegram Horoscope Bot

Персональный бот гороскопа для Telegram с поддержкой русского, английского и китайского языков.

## 📋 Что делает бот

- ✨ Выбор знака зодиака
- 📅 Ввод даты и времени рождения
- 🌍 Поддержка 3 языков (Русский, English, 中文)
- 💎 Платная подписка через Telegram Stars ($1/месяц)
- 📬 Ежедневная рассылка для подписчиков
- 🎁 Демо-версия для всех

## 🚀 Быстрый старт

### Шаг 1: Клонировать репозиторий
```bash
git clone https://github.com/kulishov-alt/telegram-horoscope-bot.git
cd telegram-horoscope-bot
```

### Шаг 2: Установить зависимости
```bash
pip install -r requirements.txt
```

### Шаг 3: Запустить бота
```bash
python main.py
```

## ⚙️ Настройка Replit

### Вариант 1: Через Replit UI

1. Заходишь на https://replit.com
2. Нажимаешь **+ Create** → **Import from GitHub**
3. Вставляешь ссылку: `https://github.com/kulishov-alt/telegram-horoscope-bot`
4. Выбираешь язык: **Python**
5. Нажимаешь **Import**
6. Replit автоматически установит зависимости
7. Нажимаешь **Run** - бот запустится!

### Вариант 2: Через команду

```bash
# Если Replit предлагает - просто нажми Run
# Он автоматически запустит main.py
```

## 🔑 Токен бота

Токен уже вставлен в код:
```python
BOT_TOKEN = "8648712684:AAHUJTDu55+BEDxvfC-ZgUHdEqG0Vas3k"
```

Если понадобится изменить, отредактируй строку в `main.py`.

## 🤖 Как использовать бота

1. Открываешь Telegram бота: https://t.me/daily_zodiac_prediction_bot
2. Нажимаешь `/start`
3. Выбираешь знак зодиака
4. Вводишь дату рождения (ДД.МM.ГГГГ)
5. Вводишь время рождения (ЧЧ:МM или "неизвестно")
6. Выбираешь язык
7. Видишь демо-гороскоп
8. Можешь подписаться за $1/месяц через Telegram Stars

## 📝 Структура кода

```
main.py
├── Импорты и настройка логирования
├── BOT_TOKEN - токен бота
├── Состояния разговора (ZODIAC, BIRTH_DATE и т.д.)
├── ZODIAC_SIGNS - словарь знаков (русский/английский/китайский)
├── HOROSCOPES - текст гороскопов по языкам
├── Функции обработки:
│   ├── start() - начало
│   ├── select_zodiac() - выбор знака
│   ├── get_birth_date() - дата рождения
│   ├── get_birth_time() - время рождения
│   ├── select_language() - выбор языка
│   ├── handle_payment() - обработка платежа
│   └── successful_payment_callback() - спасибо за платёж
└── main() - запуск бота

requirements.txt
└── Зависимости (python-telegram-bot, pytz)
```

## 💳 Платежи (Telegram Stars)

Бот использует **Telegram Stars** - встроенную систему платежей Telegram.

- Пользователь платит прямо в Telegram
- Не нужна отдельная платёжная система
- Безопасно и надёжно
- Telegram берёт 30% комиссии

## 🔄 Рассылка подписчиков

**Сейчас:** Рассылка не реализована в коде

**Как добавить рассылку:**

1. Сохраняешь подписчиков в Google Sheets или базу данных
2. Используешь APScheduler для отправки сообщений в определённое время
3. Скрипт отправляет гороскоп каждому подписчику в его часовой пояс

**Пример кода для рассылки (добавить в main.py):**
```python
from apscheduler.schedulers.background import BackgroundScheduler
import pytz

async def send_daily_horoscope():
    # Получаешь всех подписчиков из базы
    # Генерируешь гороскоп
    # Отправляешь каждому
    pass

scheduler = BackgroundScheduler()
scheduler.add_job(send_daily_horoscope, 'cron', hour=8, minute=0)
scheduler.start()
```

## 📊 База подписчиков

Сейчас данные подписчиков логируются в консоль. Для полной функциональности:

**Вариант 1: Google Sheets**
```python
from google.oauth2.service_account import Credentials
import gspread

# Подключаешься к Google Sheets
# Сохраняешь данные подписчиков
```

**Вариант 2: SQLite (локальная база)**
```python
import sqlite3

conn = sqlite3.connect('subscribers.db')
cursor = conn.cursor()

cursor.execute('''
    CREATE TABLE IF NOT EXISTS subscribers (
        user_id INTEGER PRIMARY KEY,
        zodiac TEXT,
        birth_date TEXT,
        birth_time TEXT,
        language TEXT,
        timezone TEXT,
        subscribed_at TIMESTAMP
    )
''')
```

## 🌍 Поддерживаемые языки

- 🇷🇺 Русский
- 🇬🇧 English
- 🇨🇳 中文 (Китайский)

## 📚 Расширение гороскопов

Гороскопы хранятся в переменной `HOROSCOPES`. Добавить новые:

```python
HOROSCOPES = {
    'russian': {
        'aries': {
            'love': 'текст про любовь',
            'work': 'текст про работу',
            'health': 'текст про здоровье',
            'advice': 'совет дня',
        },
        # Добавить все 12 знаков
    },
    # Добавить english и chinese
}
```

## 🐛 Решение проблем

**Проблема:** "ModuleNotFoundError: No module named 'telegram'"
- **Решение:** `pip install -r requirements.txt`

**Проблема:** Бот не отвечает
- **Решение:** Проверь что токен верный, и бот запущен

**Проблема:** Платежи не работают
- **Решение:** Проверь что Telegram Stars включены в @BotFather

## 📞 Поддержка

Если что-то не работает:
1. Проверь консоль Replit - там могут быть ошибки
2. Убедись что все зависимости установлены
3. Перезапусти бота (нажми Run ещё раз)

## 📄 Лицензия

MIT License - используй как угодно!

---

**Бот создан для проекта Personal Horoscope 2025**

Автор: @daily_zodiac_prediction_bot
