# API и оформление

Подключите `src/telegram-spoiler.css`. Функции экспортируются из `src/telegram-spoiler.js`:

- `enhanceSpoilers(root = document, options = {})` инициализирует подходящие `span[data-spoiler]` в `root` и возвращает массив контроллеров.
- `createSpoiler(element, options = {})` инициализирует один `span` и возвращает его контроллер. Повторный вызов вернёт тот же контроллер.

## Несколько спойлеров в одном сообщении

```html
<p data-spoiler-group>Встречаемся в <span data-spoiler>22:40</span> на <span data-spoiler>Северном холме</span>.</p>
```

Клик, касание, клавиатура или `reveal()` на одном из фрагментов раскрывают все инициализированные скрытые спойлеры в ближайшей обёртке `data-spoiler-group` одной волной. Соседние сообщения не затрагиваются. Без обёртки спойлеры независимы. `hide()` скрывает только один фрагмент.

## Опции

Опции: `label` (доступное имя кнопки, по умолчанию `Show spoiler`), `duration` (миллисекунды, по умолчанию `420`, при `0` раскрытие мгновенное). `data-spoiler-label` переопределяет имя для отдельного фрагмента. Не включайте скрытый текст в это имя.

```js
import { enhanceSpoilers } from './src/telegram-spoiler.js';
const [spoiler] = enhanceSpoilers(document, { label: 'Показать спойлер', duration: 340 });
spoiler.reveal();
spoiler.hide();
```

Контроллер также предоставляет `element`, `revealed`, `refresh()` для пересчёта оформления после изменений темы/раскладки и `destroy()` для снятия эффекта и обработчиков перед удалением элемента.

```css
[data-spoiler] {
  --tg-spoiler-cover: #294d6a;
  --tg-spoiler-dust: #b7d5eb;
}
```

Подложка должна быть непрозрачной. Внутри фрагмента можно использовать `<em>` или `<strong>`, но не вкладывать ссылки, кнопки, поля и другие спойлеры. Enter и пробел открывают скрытый фрагмент; `prefers-reduced-motion` отключает движение.

Текст уже есть в HTML: это визуальный эффект, не защита данных. См. [быстрый старт](https://github.com/illussioon/Telegram-Spoiler-JS/wiki/Getting-Started).