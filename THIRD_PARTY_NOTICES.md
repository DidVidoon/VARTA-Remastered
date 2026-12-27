# VARTA Remastered · авторство й ліцензії

Незалежний проєкт DidVidoon на основі [VARTA для Decky Loader 1.0.22](https://github.com/HARd/varta-decky/tree/v1.0.22). Команди VARTA, Ігрового пристанку та Decky, а також Valve не є видавцями цього плагіна. Згадки назв вказують на походження коду, джерела інформації або сумісність. Окремий дозвіл на використання назви VARTA в назві проєкту не підтверджено.

## Код і графіка

Повний текст MIT та повідомлення про авторство містить [LICENSE](LICENSE).

- Copyright (c) 2026 VARTA Remastered contributors. Незалежні зміни, власні значки та засіб повторного компонування.
- Copyright (c) 2026 VARTA contributors. [Оригінальна ліцензія](https://github.com/HARd/varta-decky/blob/v1.0.22/LICENSE) поширюється на запозичений код VARTA.
- Copyright (c) 2022 Decky Loader Contributors. Первинний шаблон плагіна.
- [Автори VARTA](https://github.com/HARd/varta-decky/tree/v1.0.22#credits) зазначають, що за основу інтеграції Пристанку взято [decky-prystanok](https://github.com/Ka3u6y6a/decky-prystanok). Copyright (c) 2026, ka3u6y6a. Original Copyright (c) 2022-2024, Steam Deck Homebrew. [Текст BSD 3-Clause](relink/decky-prystanok.LICENSE). Серед джерел підходу до показу на сторінці гри автор цього плагіна згадує [ProtonDB Badges](https://github.com/OMGDuke/protondb-decky). Від 0.1.8 Remastered додає власний маркер через маршрут Decky.
- Першоджерелом початкової бази розробників VARTA називає розширення [POHRAI/NE HRAI: Steam Developers Tracker](https://chromewebstore.google.com/detail/pohraine-hrai-steam-devel/mcmmldkegalnagpcokhkppcpjecfcfje) від [forzi4life](https://x.com/forzi4life).

Від 0.1.8 значки реалізовані власними SVG. Жодних прав на державні символи, чужі назви, знаки або дані сервісів цим не надається.

## Бібліотеки Decky

**Плагін використовує @decky/api 1.2.0 та @decky/ui 5.0.4 авторства SteamDeckHomebrew Team. На бібліотеки та їх використання поширюється GNU Lesser General Public License 2.1.** [Повний текст LGPL 2.1](relink/api/LICENSE) однаковий в обох npm-пакетах. Гарантії відсутні в межах, визначених ліцензіями.

- [@decky/api 1.2.0](https://github.com/SteamDeckHomebrew/loader-api/tree/4c004aa33ac5e244b6ef4bbfc71310797427d3b5) частково включено в `dist/index.js` під час збірки Rollup. Вихідні файли бібліотеки з npm без змін, конфігурація TypeScript та декларації доступні в [relink/api](relink/api). Компонувальник підставляє назву плагіна й вилучає невикористані експорти.
- [@decky/ui](https://github.com/SteamDeckHomebrew/decky-frontend-lib) використовується через `DFL` середовища Decky. Реалізація UI відсутня в архіві плагіна. Можна використовувати сумісну змінену версію в Decky. React та JSX також надає середовище.
- Дозволено змінювати плагін для власних потреб та здійснювати зворотну розробку для налагодження цих змін. За §6(a) LGPL 2.1 надаються вихідні файли бібліотеки, машинозчитуваний код плагіна в ZIP і [засоби для повторного компонування](relink/README.md). Підпис видавця для локального встановлення через Developer не потрібний.
- @decky/rollup 1.0.2 — засіб збірки. Copyright (c) 2024, Steam Deck Homebrew. [BSD 3-Clause](relink/BSD-3-Clause.txt). Інші інструменти збірки отримуються окремо через npm за власними ліцензіями.

## Графіка попередніх випусків

У версіях 0.1.4, 0.1.6 і 0.1.7 використано три контури **Font Awesome Free 5.15.4 by @fontawesome, Copyright 2021 Fonticons, Inc.** за [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Ліцензійне повідомлення Font Awesome](https://github.com/FortAwesome/Font-Awesome/blob/5.15.4/LICENSE.txt). Оригінали [shield-alt](https://github.com/FortAwesome/Font-Awesome/blob/5.15.4/svgs/solid/shield-alt.svg), [closed-captioning](https://github.com/FortAwesome/Font-Awesome/blob/5.15.4/svgs/solid/closed-captioning.svg) і [volume-up](https://github.com/FortAwesome/Font-Awesome/blob/5.15.4/svgs/solid/volume-up.svg) надійшли через [модуль Пристанку у VARTA](https://github.com/HARd/varta-decky/blob/v1.0.22/src/icons.ts). Зміни включали масштабування, колір, фон і варіанти форми. У 0.1.4 також використано UkrLibraryIcon і UkrStoreIcon з VARTA. Це повідомлення збережено для користувачів попередніх випусків.

## Дані

Ліцензії коду не регулюють доступ до сторонніх баз. Дистрибутив не містить баз і користувацького кешу.

- [VARTA API](https://api.varta.games/) пропонує розробникам звернутися до команди щодо доступу. Умови доступу для цього проєкту та право передавати копії бази третім особам потребують окремого підтвердження.
- [Ігровий пристанок](https://prystanok.com.ua/about) документує [API для Steam, с. 3](https://prystanok.com.ua/files/prystanok-api-documentation.pdf#page=3) і публікує [політику приватності](https://prystanok.com.ua/privacy-policy). Документація описує параметри й помилки запитів. Окремих умов поширення даних та конкретної квоти запитів за час у цих джерелах не знайдено.

Перед публічним розповсюдженням варто погодити доступ, строки кешування й атрибуцію з власниками обох сервісів.
