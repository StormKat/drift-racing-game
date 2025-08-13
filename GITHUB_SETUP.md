# Настройка GitHub репозитория

## Шаги для загрузки проекта на GitHub:

### 1. Создайте репозиторий на GitHub:
- Зайдите на https://github.com
- Нажмите "New repository"
- Название: `drift-racing-game`
- Описание: "3D гоночная игра с дрифтом на Unreal Engine 5.3"
- Выберите "Public" или "Private"
- НЕ ставьте галочки (README, .gitignore уже есть)

### 2. Подключите локальный репозиторий к GitHub:
```bash
git remote add origin https://github.com/YOUR_USERNAME/drift-racing-game.git
git branch -M main
git push -u origin main
```

### 3. Замените YOUR_USERNAME на ваше имя пользователя GitHub

## Альтернативный способ (через GitHub CLI):
```bash
# Установите GitHub CLI
brew install gh

# Авторизуйтесь
gh auth login

# Создайте репозиторий
gh repo create drift-racing-game --public --source=. --remote=origin --push
```

## После загрузки:
- Проект будет доступен по ссылке: https://github.com/YOUR_USERNAME/drift-racing-game
- На стационарном ПК можно будет клонировать: `git clone https://github.com/YOUR_USERNAME/drift-racing-game.git`
