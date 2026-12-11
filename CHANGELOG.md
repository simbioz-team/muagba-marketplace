# Изменения

Формат: [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/).

## [0.1.5] — 2026-12-11

### Изменено

- `muagba-opencode` `0.3.2` (check-run, продолжение с упавшего шага).

## [0.1.4] — 2026-12-11

### Изменено

- `docsys-opencode` `0.4.4`: правило «main — выпущенное состояние» —
  `scripts/release_check.py` и job `release-guard` в CI.
- `muagba-opencode` `0.3.1`: тот же сторож в базе; в `AGENTS.md` порядок
  выпуска называет правило прямо.
- README: `#main` больше не приносит невыпущенное — ветка обязана стоять на
  теге версии.

## [0.1.3] — 2026-12-11

### Изменено

- `muagba-opencode` `0.3.0`: единый источник правил имён веток и деревьев
  (`.opencode/branch-rules.json`), хук `branch_guard.sh`, проверка
  `feature`/`branch` в `muagba_dispatch`, деревья `feature-*` в уборщике и
  новая проба `git.branch-rules` (ломающее: проект должен положить файл).

## [0.1.2] — 2026-12-11

### Изменено

- `docsys-opencode` `0.4.3`: автозапись `.opencode/docsys-home` при старте,
  строка в `.worktreeinclude`, тесты.

## [0.1.1] — 2026-12-11

### Изменено

- `muagba-opencode` `0.2.2`: `plugin-root` находит плагин при установке
  `github:`-источником (`.opencode/muagba-root`).

## [0.1.0] — 2026-12-11

### Добавлено

- Манифест маркетплейса `muagba` с двумя плагинами, прибитыми к тегам:
  - `muagba-opencode` `v0.2.1`;
  - `docsys-opencode` `v0.4.2`.
- Подключение через `extraKnownMarketplaces` + `enabledPlugins`,
  `autoUpdate` выключен по умолчанию: база добавляет запреты, обновление
  должно быть осознанным.

### Проверено

- OpenCode 2.5.1 CLI не читает `extraKnownMarketplaces`/`enabledPlugins`:
  `plugin list` плагины маркетплейса не видит, `plugin add name@marketplace`
  уходит в npm. Рабочая замена — `github:...#semver:^X.Y.0`: плагин
  ставится на тег и обновляется внутри диапазона.
