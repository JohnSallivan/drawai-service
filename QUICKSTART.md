# Быстрый старт DrawAI Service

## Требования

- Python 3.9 или выше
- Docker и Docker Compose (опционально)
- Perplexity API ключ

## Установка

### 1. Клонирование репозитория

```bash
git clone https://github.com/JohnSallivan/drawai-service.git
cd drawai-service
```

### 2. Настройка окружения

Создайте файл `.env` в папке `backend/`:

```bash
cp backend/.env.example backend/.env
```

Добавьте ваш Perplexity API ключ:

```
PERPLEXITY_API_KEY=your_api_key_here
```

### 3. Установка зависимостей

```bash
cd backend
pip install -r requirements.txt
```

### 4. Запуск сервиса

```bash
python -m app.main
```

Сервис будет доступен по адресу `http://localhost:8000`

## Запуск с Docker

```bash
docker-compose up -d
```

## Проверка работы

Откройте в браузере:
- API документация: http://localhost:8000/docs
- Health check: http://localhost:8000/health

## Дополнительно

Для подробной информации см. [README.md](README.md)
