# Tactix

Український сервер Minecraft 1.20.1.

**[Завантажити лаунчер для Windows](../../raw/HEAD/TactixLauncherGUI.exe)**: запусти, впиши нік і натисни «Грати». Гру, моди й скіни він поставить і оновлюватиме сам.

### Mac і Linux

1. Встанови [Prism Launcher](https://prismlauncher.org) і увійди в обліковий запис Minecraft.
2. Завантаж [Tactix.mrpack](../../raw/HEAD/Tactix.mrpack).
3. У Prism Launcher: **Add Instance → Import**, вибери цей файл.
4. Запусти збірку й додай сервер `tactix.pp.ua`.

Після оновлення сервера завантаж і імпортуй файл ще раз.

## Для адміністрації

- `tactix_launcher.json`: адреса сервера й сайту. Лаунчер перечитує її під час кожного запуску.
- `manifest.json` (список і хеш) та `files` (моди й скіни) заповнює `github.bat`, руками не змінювати.

| Поле `tactix_launcher.json` | Що це |
|---|---|
| `server_host`, `server_port` | адреса й порт гри |
| `site_url` | сайт сервера: новини й кабінет |
