# LYKKE kids: демо главной

## Что сделано
- `src/pages/index.astro` (и служебная `404.astro`), Astro 5. Блоки по `design/concept.md`: hero → day → groups → team → reviews → start → contacts (+ футер внутри вечернего фона, нижняя панель «Подзвонити | Написати» на телефоне).
- H1 точно как в `veon-concept`. Title и description по концепции (description 145 символов). `lang="uk"`, `noindex` из базы. JSON-LD `ChildCare` (адрес, телефон, e-mail, часы, sameAs Instagram и Facebook, без priceRange и рейтинга).
- Токены: `src/styles/tokens.css` (штамп Hallmark в первой строке, все 7 HEX из концепции, `@font-face`). Шрифты Geologica и Golos Text: локальные variable woff2 (кириллица + латиница) из `@fontsource-variable` 5.3.0, `font-display: swap`, preload только Geologica cyrillic.
- Движение (5 эффектов, transform/opacity/clip-path, reduced-motion выключает всё): 1) clip-path панорамы в hero; 2) «годинник дня», sticky ≥1024 px (crossfade со сдвигом 8 px); 3) шкала возраста (scaleX на десктопе, scaleY на телефоне); 4) появление фото команды и цитат отзывов; 5) hover и нажатие кнопок и ссылок.
- `data-rec`: R-001, R-002, R-003, R-005, R-006, R-008, R-012, R-013, R-014, R-018, SEO-R002, SEO-R005, SEO-R008.
- Внешние ссылки только разрешённые: tel, Viber, mailto, Instagram, Facebook, Google Maps (ссылкой). Будущие страницы через `FutureLink` («Розділ у розробці»). Ссылок на домен клиента нет.

## Фото (медиатека WordPress клиента, `/wp-json/wp/v2/media`, оригиналы `-scaled.jpg` 2560 px)
| Файл в `src/assets/photos/` | Источник |
|---|---|
| hero-room-wide / hero-room-43 (кадры) | 2024/02/IMG_1246-scaled.jpg |
| day-zaniattia | 2024/02/впевнений_старт-scaled.jpg |
| day-ihry | 2024/02/IMG_1216-scaled.jpg |
| weekend-konstruktor | 2024/02/IMG_1224-scaled.jpg |
| start-adaptatsiia | 2024/02/_вік-scaled-e1707860416131.jpg |
| contacts-vkhid | 2024/02/IMG_1254-scaled.jpg |
| team-oksana-ipakian | 2024/01/IMG_9908-scaled.jpg |
| team-viktoriia, -anhelina, -lida, -iryna, -nastia | 2022/12/lykke-team-*.webp (оригиналы 720×900) |
| logo/lykke-logo.png (+ светлая копия для тёмного фона) | 2023/01/Group-1889.png (150×44) |

Astro генерирует WebP со `srcset`. Фото Smart Start с ноутбуком (img-3.png) не используется.

## Тексты
Все тексты взяты с главной страницы клиента: расписание, группы, «Що входить у вартість», FAQ о документах и питании, «Перші дні без хвилювань», команда, цитата засновниці. Отзывы — три реальных отзыва Google из блока «Нам довіряють найцінніше»: полный текст доступен в «Читати повністю». Имён авторов на странице клиента нет, подписан только первый отзыв («мама Юля»), поэтому у остальных стоит «Відгук у Google».

## Отступления и ограничения
- Ни рейтинга Google, ни цены садка выходного дня (R-009), ни возраста приёма с 1,5 года (R-004), ни юрлица в демо нет. Для С2 есть мягкая строка «Дитині ще немає двох років? Зателефонуйте…».
- Валерия (логопед) и Доминика (хореограф) указаны текстом: их фото на сайте нет.
- Логотип есть только в PNG 150×44, поэтому на retina он мягковат (вектор — R-later).
- Hallmark: 0 FAIL, 0 REFLEX. От 7b (чистый белый `#FFFFFF`) отказ записан в штампе: так требует концепция. F20 (шкала 2 + 1) — намеренная «лесенка» возрастов. WARN 49 — статическая эвристика: у `.btn` уже стоит `nowrap`.
- `astro check`, ESLint и Playwright в проект не добавлялись (база демо). Проверка e2e сделана скриптом студийного Playwright: нет горизонтального скролла на 320/375/390/768/1024/1440, CTA на первом экране, меню, нижняя панель, порядок секций, H1, отсутствие ссылок на домен клиента.
