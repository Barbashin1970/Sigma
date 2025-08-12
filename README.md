# Sigma
демо-интерфейс фреймворка Сигма

# Фреймворк «Сигма» — демо-интерфейс (статический сайт)

Демонстрационный многостраничный фронтенд для показа MVP фреймворка «Сигма»: создание/управление цифровыми объектами, d0sl-регламенты, поиск/отчёты, дашборд руководителя, а также проекты **ПОП**, **Сигма-строй**, **Платформа АРХИ**, **Видеодетекция**.
Проект — **чистый статик** (HTML/CSS/JS, без сборки и бэкенда).

## Структура

```
/ (корень репо)
  index.html                  # старт/логин: выбор режима и ролей
  sigma_mvp_interface.html    # главная страница MVP (навигация по ролям/проектам)
  data_import.html            # импорт и валидация данных (демо)
  digital_objects.html        # цифровые объекты и шаблоны
  search_reports.html         # поиск, выдача, отчёты
  d0sl_interface.html         # редактор и шаблоны d0sl
  leader_dashboard.html       # дашборд руководителя
  pop_interface.html          # проект ПОП
  stroy_interface.html        # проект Сигма-строй
  arhi_interface.html         # проект Платформа АРХИ
  video_detection_interface.html  # проект Видеодетекция
  user_manual.html            # инструкция пользователя
  assets/                     # (опционально) иконки/шрифты/картинки
  vercel.json                 # (опционально) настройки Vercel
```

> Все **ссылки между страницами — относительные** (без ведущего `/`), например:
> `<a href="d0sl_interface.html">Редактор d0sl</a>`

## Быстрый старт локально

```bash
# из корня репозитория
python3 -m http.server 8080
# затем в браузере: http://localhost:8080/
```

Почему не `file://`? Так корректнее работают относительные пути и `localStorage`.

## Деплой на Vercel (рекомендуется для демо)

1. Запушьте репозиторий на GitHub.
2. На [https://vercel.com](https://vercel.com) → **Add New Project** → Import Git Repository → **Framework Preset: Other**.
3. **Build Command:** *(пусто)*
   **Output Directory:** `.` (или `public`, если файлы там)
   **Install Command:** *(пусто)*
4. Deploy. Vercel выдаст превью и прод-URL.

Опциональный `vercel.json` (красивые URL и кэш заголовки):

```json
{
  "cleanUrls": true,
  "trailingSlash": false,
  "headers": [
    { "source": "/(.*)", "headers": [{ "key": "Cache-Control", "value": "public, max-age=300" }] }
  ]
}
```

## Деплой на GitHub Pages (альтернатива)

**Вариант /docs/**
Переместите все файлы в `/docs`, затем в **Settings → Pages**:
Source: *Deploy from a branch* → `main` / `docs`.

**Вариант Actions**
`.github/workflows/pages.yml`:

```yaml
name: Deploy Pages
on: { push: { branches: [ main ] } }
permissions: { contents: write, pages: write, id-token: write }
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: mkdir -p build && cp -r * build/ || true
      - uses: actions/upload-pages-artifact@v3
        with: { path: build }
      - uses: actions/deploy-pages@v4
```

Добавьте пустой `.nojekyll` в корень публикации.

## Важные заметки

* **localStorage**: используется для имитации авторизации/состояния. В проде заменяется API.
* **Дата/локаль**: в интерфейсах применён формат `дд.мм.гггг` для отображения; поля ввода могут быть HTML-date.
* **Безопасность**: демо, данные фиктивные. Пароль на стартовой странице — **любой** («демо-версия»).
* **Браузеры**: тестировалось в Chromium/Chrome/Edge. Для Safari/Firefox проверьте поддержку `localStorage`/`date`.

## Лицензия

Демо-проект для презентации. Уточните условия распространения с владельцем репозитория/заказчиком.
