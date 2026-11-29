<div align="center">

# ● prism-discord
### *Командный центр, конструктор эмбедов и автоматизация ботов Discord*

[![CI](https://github.com/an1zy/prism-discord/actions/workflows/build.yml/badge.svg?style=for-the-badge)](https://github.com/an1zy/prism-discord/actions/workflows/build.yml)
[![Python](https://img.shields.io/badge/python-3.9%2B-18181b.svg?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-win_|_linux_|_mac-18181b.svg?style=for-the-badge)](#)
[![Release](https://img.shields.io/badge/release-windows_x64-18181b.svg?style=for-the-badge)](https://github.com/an1zy/prism-discord/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-18181b.svg?style=for-the-badge)](LICENSE)

[English](README.md) · **Русский**

<br/>

<img src="assets/logo.png" alt="Логотип prism-discord" width="180" />

</div>

---

Терминальная студия для сборки эмбедов, управления профилями ботов и вебхуков, а также запуска постоянных модулей (тикеты с модальными окнами и HTML-стенограммами, AutoMod, ИИ-ассистент, приветствия, розыгрыши и выдача ролей).

## Возможности

- **Тикет-система**: развёртывание панели тикетов с модальными формами Discord, приватными ветками, пингом поддержки и экспортом `.html`-стенограммы при закрытии.
- **AutoMod и модерация**: защита от инвайтов, флуда, капса и банвордов, плюс команды в чате (`!ban`, `!kick`, `!mute`, `!unmute`, `!clear`, `!warn`, `!slowmode`).
- **ИИ-ассистент**: интеграция с Google Gemini, OpenAI, Groq и OpenRouter с памятью контекста по пользователям и триггерами по каналу/упоминанию.
- **Welcomer и авто-роли**: выдача стартовой роли и отправка приветственной карточки новым участникам.
- **Интерактивные компоненты**: кнопки, выпадающие списки (до 25 пунктов) и розыгрыши с таймером, сохраняемые в `components.json`.
- **Фоновый режим и трей**: сворачивание слушателя в системный трей Windows (`--tray`).

## Быстрый старт

### Готовый EXE (Windows)

Скачайте `prism_windows_x64.exe` со страницы [Releases](https://github.com/an1zy/prism-discord/releases).

### Запуск из исходников

```bash
git clone https://github.com/an1zy/prism-discord.git
cd prism-discord
pip install -r requirements.txt
python prism.py
```

## Использование CLI

```bash
# Запустить слушатель 24/7 в консоли
python prism.py --listen --bot "MyBot"

# Запустить слушатель свёрнутым в системный трей Windows
python prism.py --listen --bot "MyBot" --tray

# Предпросмотр и список шаблонов
python prism.py --preview rules
python prism.py --list

# Отправить шаблон через вебхук
python prism.py --send announcement --webhook "https://discord.com/api/webhooks/..."
```

## Сборка из исходников

```bash
python build_exe.py
```

Исполняемый файл появится в `dist/prism_windows_x64.exe`.
