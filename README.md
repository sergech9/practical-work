# GIT шпаргалка

### Инициализация репозитория
```bash
git init
```


### Добавление файлов
```bash
git add
```


### Первый коммит
```bash
git commit -m "Initial commit"
```


### История коммитов
```bash
git log
```


### Генерация ключа
```bash
ssh-keygen -t ed25519 -C "email@example.com"
```


### Просмотр публичного ключа
```bash
cat ~/.ssh/id_ed25519.pub
```


### Проверка соединения с GitHub
```bash
ssh -T git@github.com
```


### Связь локального и удалённого репозитория (через HTTPS или SSH)
```bash
git remote add origin git@github.com:username/repo.git
```
или
```bash
git remote add origin https://github.com/username/repo.git
```


### Отправить изменения
```bash
git push -u origin main
```


### Просмотр статуса
```bash
git status
'''
