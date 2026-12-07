# Parts Unlimited — бронь для самовывоза

Учебный проект по программной инженерии. Мы добавляем в каталог возможность отложить запчасть и получить код выдачи.

Покупатель видит остаток по артикулу и выбирает количество. Система подтверждает бронь только при достаточном остатке. Данные хранятся в SQLite.

В Issues ведём учебный бэклог Parts Unlimited и задачи по бронированию. В Wiki описываем запуск и работу команды.

## Материалы практических

- [Wiki проекта](https://github.com/Arkuz-NM/parts-unlimited-pickup/wiki)
- [Документация команды и события](https://arkuz-nm.github.io/Docs/)
- [Учебный проект GitHub](https://github.com/orgs/Arkuz-NM/projects/1)

## Откуда берутся тестовые задачи

Для 2.0 используем опубликованный Microsoft шаблон `Gen-PartsUnlimited` из [AzDevOpsDemoGenerator](https://github.com/microsoft/AzDevOpsDemoGenerator). Исходный генератор собираем на .NET 8. Python-скрипт читает шаблон из каталога публикации и переносит в GitHub Issues эпики, функции, элементы бэклога, задачи, ошибки, вехи и иерархию.

Предварительный просмотр показывает состав и связи. Для записи нужны учебный репозиторий и GitHub Project у одного владельца, а также доступ GitHub CLI к Projects.

```bash
python3 import_backlog.py --template путь/к/опубликованному/Templates/Gen-PartsUnlimited
python3 import_backlog.py --template путь/к/опубликованному/Templates/Gen-PartsUnlimited \
  --repo Arkuz-NM/parts-unlimited-pickup --project 1 --apply
```
