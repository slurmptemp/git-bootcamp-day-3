# LAB — день 3

Отчёт о выполнении домашнего задания дня 3 в рамках курса ["Интенсив по погружению в GIT"](https://slurm.io/git-intensive): построение реальной истории на ветке `main` с использованием Conventional Commits, разделение изменений через `git add -p` и публикация релиза через annotated тег `v0.1.0`.

## Содержание

- [LAB — день 3](#lab--день-3)
  - [Содержание](#содержание)
  - [Шаг 1. Initial commit](#шаг-1-initial-commit)
  - [Шаг 2. chore: .gitignore](#шаг-2-chore-gitignore)
  - [Шаг 3. feat(tasks): complete\_task](#шаг-3-feattasks-complete_task)
  - [Шаг 4. fix(tasks): валидация через add -p](#шаг-4-fixtasks-валидация-через-add--p)
  - [Шаг 5. feat(tasks): delete\_task](#шаг-5-feattasks-delete_task)
  - [Шаг 6. docs: расширенный README и LAB](#шаг-6-docs-расширенный-readme-и-lab)
  - [Релиз: тег v0.1.0](#релиз-тег-v010)
  - [Почему именно v0.1.0](#почему-именно-v010)
  - [Финальная история](#финальная-история)

## Шаг 1. Initial commit

В `Initial commit` добавлены:
- README.md
- tasks.py

коммит оставлен без префикса Conventional Commits ( спецификация появилась годами позже svc git, большинство утилит игнорируют изначальный коммит из Семантического Версионирования ).

## Шаг 2. chore: .gitignore

`.gitignore` взят с

https://www.toptal.com/developers/gitignore/api/python

приведён к минималистичному виду

```bash
### Python ###
# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]
*$py.class

# Environments
.env
.venv
env/
venv/
ENV/
env.bak/
venv.bak/
```
согласно заданию.

## Шаг 3. feat(tasks): complete_task

В `tasks.py` добавлена функция завершения задачи

```python
def complete_task(index):
    """Пометить задачу с индексом index как выполненную."""
    if 0 < index <= len(tasks):
        tasks[index - 1]["done"] = True
```

придерживаясь `Conventional Commits` коммит содержит:
- тип `feat` - так как добавлена новая функциональность;
- область `tasks` - так как редактируем компонент Бизнес-логики в tasks.py скрипте;

## Шаг 4. fix(tasks): валидация через add -p

Было 2 `hunks` для коммита выбран 1й:
```python
diff --git a/tasks.py b/tasks.py
index 291c21b..37e41e9 100644
--- a/tasks.py
+++ b/tasks.py
@@ -4,6 +4,8 @@ tasks = []
 
 
 def add_task(title):
+    if not title or not title.strip():
+        raise ValueError("Название задачи не может быть пустым")
     tasks.append({"title": title, "done": False})
     print(f"Задача добавлена: {title}")
 
(1/2) Stage this hunk [y,n,q,a,d,j,J,g,/,e,?]? y
@@ -20,3 +22,10 @@ def complete_task(index):
     """Пометить задачу с индексом index как выполненную."""
     if 0 < index <= len(tasks):
         tasks[index - 1]["done"] = True
+
+
+def delete_task(index):
+    """Удалить задачу по индексу."""
+    if 0 < index <= len(tasks):
+        removed = tasks.pop(index - 1)
+        print(f"Задача удалена: {removed['title']}")
(2/2) Stage this hunk [y,n,q,a,d,K,g,/,e,?]? n
```

Скриншот интерактивной сессии `git add -p`:

![git add -p](screenshots/03-add-p.png)

## Шаг 5. feat(tasks): delete_task

Оставшийся hunk закоммитили обычным `git add`. Перед коммитом проверили `git diff --staged`.

Скриншот `git diff --staged` перед коммитом:

![git diff --staged](screenshots/02-diff-staged.png)

## Шаг 6. docs: расширенный README и LAB

Добавлено:
- Оглавление;
- Разделы "Установка" (code block + `<details>`);
- "Лицензия" (ссылка);
- TODO (чеклист);
- Создан LAB.md на основе шаблона, вносились только правки по тексту;

Коммит сделан через VsCode.

## Релиз: тег v0.1.0

После шага 6 запушили `main`, поставили annotated тег и запушили его:

```bash
git push origin main
git tag -a v0.1.0      # многострочное сообщение через редактор
git push origin v0.1.0
```

Скриншот вывода `git show v0.1.0` (видно `tag` объект, автора, сообщение):

![git show v0.1.0](screenshots/04-show-tag.png)

Скриншот публикации тега (`git push origin v0.1.0` или страница Releases/Tags на GitHub):

![Тег запушен](screenshots/05-tag-pushed.png)

## Почему именно v0.1.0

Выбран `v0.1.0`, а не `v1.0.0` так как ориентировались на:
- Начало разработки;
- Стабильность API (мы только начали — менять что угодно);
- По SemVer мажорная `0.x` — особое соглашение «всё может ломаться»;

Тэг выбран annotated, а не lightweight так как:
- GitHub показывает в Releases только annotated;
- В annotated есть автор/дата/сообщение релиза;

## Финальная история

Скриншот ниже сделан **сразу после `git push origin v0.1.0`**, до того как был добавлен этот же `LAB.md` со скриншотами. На нём видно 6 коммитов; на последнем — `HEAD -> main, tag: v0.1.0` (тег и HEAD на одном коммите):

![git log на момент релиза v0.1.0](screenshots/01-git-log.png)

После того как я закоммитил актуализацию `LAB.md` со ссылками на скрины 1/4/5, в репозитории появился 7-й коммит. Теперь `HEAD -> main` указывает на него, а тег `v0.1.0` остался на 6-м коммите — на том же, где и был в момент релиза. Тег не двигается за веткой — это и есть его свойство, которое отличает его от ветки.
