# Говорунчик — бесплатные материалы

Здесь храним направления, звуки и бесплатные задания для [приложения «Говорунчик»](https://4ictota.github.io/govorunchik/).
Исходник `catalog.json` задаёт порядок направлений и кнопок. В [наборе для твёрдого Л](packages/hard-l/exercises/) находятся шесть заданий.
Поле `exerciseOrder` задаёт порядок их показа. При добавлении задания
включите его ID в список один раз.
Опубликованная версия доступна в [последнем релизе](https://github.com/4ICTOTA/govorunchik-content/releases/latest).
В [«Назови картинку»](packages/hard-l/exercises/word-pictures.json) можно
менять слоги, слова, иллюстрации, подсказки и время ответа и повтора.
В [«Чистоговорках с Милой»](packages/hard-l/exercises/mila-rhymes.json)
настраиваются слоги, фразы, картинки, темп и паузы.
В [«Стихах в картинках»](packages/hard-l/exercises/picture-poems.json)
можно менять подборку стихотворений, их названия, строки, рисунки к каждой
паре строк и темп показа. Для версий с 1.2.0 нужна сборка приложения с поддержкой
`picturePoems`. Форматы описаны в `docs/CONTENT.md` соседнего проекта приложения.

## Добавление набора

1. Создайте `packages/<id>/exercises/<exercise-id>.json` и добавьте файлы
   в `packages/<id>/media/`. Для упражнения формата 2 обязательны `entryId`
   и `phonemeIds`. Имя JSON должно совпадать с `id`.
2. В `catalog.json` укажите для набора `id`, `version`, `title`,
   `description` и `source` с путём к папке. Увеличьте `revision`.
   При изменении файлов нужна новая `version`. Для уже опубликованного
   неизменного ZIP укажите его `publishedRevision`.
3. Соберите каталог, проверьте задания на Android и получите методическое
   одобрение. Команды выполняются из соседнего `govorunchik-app`.
   Подробности и образцы находятся в его `docs/CONTENT.md`.

```sh
fvm dart run tool/content.dart build ../govorunchik-content
fvm dart run tool/preview.dart "$device" ../govorunchik-content
```

## Публикация

В Git входят исходники. Сборщик формирует индекс заданий, ZIP и
[каталог v3](https://github.com/4ICTOTA/govorunchik-content/releases/latest/download/catalog-v3.json).
Код приложения, платные материалы, персональные данные и ключи здесь запрещены.

Коммит в `main` сам по себе не выпускает каталог. По поручению владельца
после сборки проверьте чистоту рабочей папки и совпадение коммита с
`origin/main`, затем выполните команду из `govorunchik-app`.

```sh
fvm dart run tool/content.dart publish ../govorunchik-content
```

Инструмент публикует новый релиз целиком. Опубликованные файлы неизменяемы.
