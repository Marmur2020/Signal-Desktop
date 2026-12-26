<!-- SPDX-License-Identifier: AGPL-3.0-only -->

# Signal Desktop for macOS 12 Monterey (Intel x64)

Неофициальный форк [signalapp/Signal-Desktop](https://github.com/signalapp/Signal-Desktop), созданный специально для того, чтобы **свежий Signal Desktop продолжал работать на macOS 12 Monterey (Intel x64)**.

> *Unofficial fork of Signal Desktop patched and built on GitHub Actions to keep Signal running on **macOS 12 Monterey (Intel x64)** by downgrading Electron to **43.x** (the last major version supporting macOS 12).*

---

## Зачем нужен этот форк?

Начиная с **Signal Desktop v8.28.0**, официальные сборки перешли на **Electron 44+**, который прекратил поддержку **macOS 12 Monterey**. Этот репозиторий берёт свежий исходный код Signal Desktop (по умолчанию **`v8.39.3`**), автоматически патчит его и собирает готовые `.dmg` и `.zip` под **Intel x64** на GitHub Actions.

---

## Скачать готовый билд

Перейдите в раздел **[Releases](https://github.com/Marmur2020/Signal-Desktop/releases)** и скачайте последнюю сборку:
- **`signal-desktop-mac-x64-8.39.3.dmg`** — установщик
- **`signal-desktop-mac-x64-8.39.3.zip`** — архив с `Signal.app`

### Первый запуск на macOS 12

Сборка подписана **ad-hoc** (без платного сертификата Apple Developer ID и нотаризации). После переноса **Signal.app** в `/Applications`, если macOS Gatekeeper заблокирует запуск, выполните в Терминале:

```bash
xattr -cr /Applications/Signal.app
```

---

## Что изменено при сборке

Workflow: [`.github/workflows/build-macos-12.yml`](.github/workflows/build-macos-12.yml)

- Откат **`electron`** на **`43.10.1`** (последняя ветка Electron с поддержкой macOS 12 Monterey).
- `minOSVersion: "21.0.1"` (Darwin 21 / macOS 12) и `LSMinimumSystemVersion: "12.0"`.
- Нативная сборка на раннере **`macos-15-intel`** с `MACOSX_DEPLOYMENT_TARGET=12.0`.
- Иконка переключена на `build/dmg/icon.icns` (совместима с macOS 12 и не требует Xcode 26 `actool`).
- Отключено автообновление (`updatesEnabled: false` в `config/production.json`), чтобы Signal не скачал официальный билд на Electron 44+/45+ и не перестал запускаться.
- Ad-hoc подпись (`identity: "-"`, `hardenedRuntime: false`).
- Апстрим-`CI` отключён на форке, чтобы не занимать очередь macOS-раннеров.
- Ослаблены строгие проверки `pnpm-workspace.yaml` и добавлен `SKIP_DEPRECATED_CHECK=1` для корректной переустановки зависимостей под Electron 43.

---

## Как пересобрать более свежую версию

Сборки Signal Desktop имеют ограниченный срок действия (~90 дней). Когда понадобится новая версия:

1. Откройте вкладку **[Actions](https://github.com/Marmur2020/Signal-Desktop/actions)**.
2. Выберите **Build Signal Desktop (macOS 12 Intel x64)**.
3. Нажмите **Run workflow**, укажите нужный тег Signal (например, `v8.40.0`) и запустите сборку.
4. Готовые `.dmg` и `.zip` автоматически появятся в **Releases** и **Artifacts**.

---

## Cryptography Notice

This distribution includes cryptographic software. The country in which you currently reside may have restrictions on the import, possession, use, and/or re-export to another country, of encryption software.
BEFORE using any encryption software, please check your country's laws, regulations and policies concerning the import, possession, or use, and re-export of encryption software, to see if this is permitted.
See <http://www.wassenaar.org/> for more information.

The U.S. Government Department of Commerce, Bureau of Industry and Security (BIS), has classified this software as Export Commodity Control Number (ECCN) 5D002.C.1, which includes information security software using or performing cryptographic functions with asymmetric algorithms.
The form and manner of this distribution makes it eligible for export under the License Exception ENC Technology Software Unrestricted (TSU) exception (see the BIS Export Administration Regulations, Section 740.13) for both object code and source code.

## License

Copyright 2013-2026 Signal Messenger, LLC

Licensed under the GNU AGPLv3: https://www.gnu.org/licenses/agpl-3.0.html
