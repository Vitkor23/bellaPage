# Сайт Беллы (демо)

Один файл `index.html` + папка `img`. Работает без сборки.

## Как выложить на GitHub Pages
1. Создайте репозиторий, например `isabel-mortgage`.
2. Загрузите в него `index.html`, `README.md` и папку `img` (кнопка **Add file → Upload files**).
3. **Settings → Pages → Branch: main / root → Save**. Через минуту сайт будет по адресу
   `https://<ваш-логин>.github.io/isabel-mortgage/`.

## Что поменять
- Номер WhatsApp — в начале `<script>`: `const PHONE = "972528906611";` и в кнопке `tel:` внизу.
- Русский и английский тексты — в объекте `T` в `<script>`. Иврит — прямо в разметке.
- Новый совет из группы — скопируйте блок `<article class="post">`.
