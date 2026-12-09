# verse-releases

Публичные сборки Verse (Android APK и Windows) — на странице [Releases](https://github.com/chickenburgerpon-web/verse-releases/releases).

Сайт: https://chickenburgerpon-web.github.io/verse-releases/ (GitHub Pages, ветка `main`, корень).

- `index.html` — сайт: скачивание, промо-видео, список обновлений (берётся из Releases через GitHub API), обратная связь.
- `assets/` — логотип, постер и промо-видео.
- `yoomoney.html` — страница возврата после входа в ЮMoney; её кладёт сборка Release из основного репозитория, не править вручную.

Обратная связь: без ключа форма открывает заготовку issue на GitHub. Чтобы письма приходили на почту без GitHub-аккаунта у отправителя, получите бесплатный ключ на web3forms.com и впишите его в `WEB3FORMS_KEY` в `index.html`.
