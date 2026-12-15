# Schedulify: сайт

Лендинг Schedulify українською: https://schedulify.sbelei.com/

Звичайні статичні файли без збірки. Сайт віддає Cloudflare Worker зі статичними файлами
(Workers static assets). Кожен push у `main` розгортає сайт через Workers Builds.

## Структура

```
public/             усе, що бачить відвідувач (і тільки це завантажується в Cloudflare)
  index.html        сторінка
  404.html          сторінка «не знайдено»
  privacy/          політика конфіденційності (англійською), адреса /privacy/
  styles.css        стилі; кольори в :root (основний #7092bf)
  script.js         мобільне меню, плавна прокрутка, анімації
  images/           логотипи, favicon, скриншоти, og-image.jpg для прев'ю посилань
wrangler.jsonc      налаштування Worker: папка public/, домен schedulify.sbelei.com
index.html          переадресація зі старої адреси crc83.github.io/schedulify-marketing
_config.yml         щоб GitHub Pages публікував лише переадресацію
```

## Перегляд локально

```bash
python3 -m http.server 4321 --directory public
```

Відкрийте http://localhost:4321

## Розгортання

Закомітити й запушити в `main`. Workers Builds виконає `npx wrangler deploy` і за хвилину
сайт оновиться. Статус збірки: Cloudflare, Workers & Pages, `schedulify-marketing`, Deployments.

### Перше налаштування (один раз)

1. Cloudflare, Workers & Pages, Create, Import a repository: обрати `crc83/schedulify-marketing`.
2. Назва Worker: `schedulify-marketing` (має збігатися з `name` у `wrangler.jsonc`).
   Build command порожній, deploy command `npx wrangler deploy`, гілка `main`.
3. Перший деплой сам створить домен `schedulify.sbelei.com` (запис DNS і сертифікат) з
   `routes` у `wrangler.jsonc`. Якщо збірка впаде на кроці домену через права токена,
   додати домен вручну: Worker, Settings, Domains & Routes, Add, Custom Domain.
4. Перевірити https://schedulify.sbelei.com/ і переадресацію зі старої адреси.

### Стара адреса

GitHub Pages не вміє справжню переадресацію (301), тому в корені репозиторію лежить
`index.html`, який одразу відправляє на новий домен. Pages лишається увімкненим з гілки
`main`, папка `/ (root)`.

## Скриншоти

Скриншоти знято з демо-центру з вигаданими дітьми й терапевтами. Реальних імен на сайті
бути не повинно. Формат WebP, ширина до 1600 px для екранів браузера і до 600 px для
телефонів; `og-image.jpg` 1200 x 630 для прев'ю у Viber, Telegram і Facebook.

## Політика конфіденційності

Сторінка англійською в `public/privacy/index.html`, адреса https://schedulify.sbelei.com/privacy/.
Стара адреса https://crc83.github.io/schedulify-privacy/ (репозиторій `schedulify-privacy`)
переспрямовує сюди.
