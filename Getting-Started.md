# Первый спойлер

Скопируйте два файла: [telegram-spoiler.js](https://github.com/illussioon/Telegram-Spoiler-JS/blob/main/src/telegram-spoiler.js) и [telegram-spoiler.css](https://github.com/illussioon/Telegram-Spoiler-JS/blob/main/src/telegram-spoiler.css). Сборщик и npm не нужны.

Создайте `index.html`, положите оба файла в соседний каталог `src/` и добавьте:

```html
<meta charset="utf-8">
<link rel="stylesheet" href="./src/telegram-spoiler.css">
<p>В конце истории <span data-spoiler>ключ оказался у смотрителя</span>.</p>
<script type="module">
  import { enhanceSpoilers } from './src/telegram-spoiler.js';
  enhanceSpoilers(document);
</script>
```

Запустите `python3 -m http.server 8000 --bind 127.0.0.1` в каталоге с `index.html` (на Windows вместо `python3` можно использовать `py`). Откройте <http://127.0.0.1:8000/>. Не открывайте файл через `file://`: браузер может блокировать ES-модули.

Нажмите на скрытую фразу: раскрытие начинается от точки нажатия. Для клавиатуры: Tab, затем Enter или пробел.

## Демо из репозитория

```sh
git clone https://github.com/illussioon/Telegram-Spoiler-JS.git
cd Telegram-Spoiler-JS
python3 -m http.server 8000 --bind 127.0.0.1
```

Откройте <http://127.0.0.1:8000/demo/>.

## Добавлять сообщения из JavaScript

Для пользовательской строки используйте `textContent`, не `innerHTML`:

```js
import { createSpoiler } from './src/telegram-spoiler.js';

function addHiddenText(message, text) {
  const fragment = document.createElement('span');
  fragment.setAttribute('data-spoiler', '');
  fragment.textContent = text;
  message.append(fragment);
  return createSpoiler(fragment);
}
```

См. [API и оформление](https://github.com/illussioon/Telegram-Spoiler-JS/wiki/API).