# Задача 5: Список литературы к курсовой

**Студент:** Воробей Д.А.

Файл `references.md` / `bib`. Ветка `apa-style` приводит записи к одному стилю оформления; ветка `add-sources` добавляет источники и правит те же строки. Разрешите конфликт списка литературы, задокументируйте шаги.

## Ход работы
Файл references.md — учебный список по программированию. Ветки apa-style и add-sources созданы из одного начального коммита. Первая унифицирует формат APA, вторая дополняет запись и добавляет источник.
```bash
git init -b main
git add .
git commit -m "Initial bibliography"
git switch -c apa-style
# изменить references.md
git commit -am "Format references in APA"
git switch main
git switch -c add-sources
# изменить те же строки и добавить источник
git commit -am "Expand bibliography"
git switch main
git merge --no-ff apa-style
git merge add-sources
```
Реальный конфликт сохранён в [evidence/conflict.txt](evidence/conflict.txt). Удалены маркеры, сохранены оба источника, уточнено название Martin, обе записи приведены к APA и упорядочены по автору.
```bash
git add references.md
git commit -m "Resolve bibliography conflict"
git log --graph --oneline --all
```
## Remote (после создания пустого публичного репозитория)
```bash
git remote add origin https://github.com/USERNAME/lab5-git-conflicts-05.git
git push -u origin --all
git pull origin main
```
Публикация и pull на GitHub ещё не выполнены.
