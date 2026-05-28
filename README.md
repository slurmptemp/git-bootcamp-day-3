# taskmanager

Учебный CLI-менеджер задач на Python. Позволяет добавлять задачи, просматривать список и помечать их как выполненные.

Минимальный API в `tasks.py`: `add_task(title)`, `list_tasks()`.

- [taskmanager](#taskmanager)
    - [Установка](#установка)
        - [Требуемые компоненты](#требуемые-компоненты)
    - [Запуск](#запуск)
    - [TODO](#todo)

## Установка

```bash
apt install python3 python-is-python3
```

### Требуемые компоненты

<details>
<summary>Требуемые компоненты:</summary>

python3

</details>

## Запуск

```bash
python3 -c "import tasks; tasks.add_task('купить хлеб'); tasks.list_tasks()"
```

## TODO
- [x] добавить функции
- [ ] добавить тесты

## Лицензия

MIT
[License text source](https://choosealicense.com/licenses/mit/)
