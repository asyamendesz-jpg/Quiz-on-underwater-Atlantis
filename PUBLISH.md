# Как опубликовать репозиторий на GitHub

На этом компьютере Git пока не установлен. Сделайте один раз:

1. Установите [Git for Windows](https://git-scm.com/download/win).
2. В папке проекта выполните:

```bash
git init
git add .
git commit -m "Initial commit: квиз «Подводная Атлантида Китая»"
```

3. Создайте пустой репозиторий на GitHub, затем:

```bash
git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГИН/quiz-atlantis-china.git
git push -u origin main
```

Или через GitHub CLI (`gh`):

```bash
gh repo create quiz-atlantis-china --public --source=. --remote=origin --push
```
