# muagba — каталог плагинов

Канонический источник плагинов мультиагентной разработки для OpenCode:
`muagba-opencode` и `docsys-opencode`.

Здесь нет кода плагинов. Два способа подключения:

- **рабочий в OpenCode CLI** — диапазон версий в `plugins`;
- **манифест маркетплейса** — для десктопного маркетплейса, совместимости с
  Claude и будущих версий OpenCode.

## Автообновление в OpenCode CLI

Проверено на OpenCode 2.5.1: CLI **не читает** `extraKnownMarketplaces` и
`enabledPlugins` — загрузчик плагинов смотрит только список `plugins`.
`opencode plugin add name@marketplace` тоже не работает: `@` понимается как
npm-скоуп.

Зато CLI умеет следить за диапазоном версий Git-пакета:

```jsonc title="opencode.jsonc"
{
  "plugins": [
    "github:simbioz-team/muagba-opencode#semver:^0.2.0",
    "github:simbioz-team/docsys-opencode#semver:^0.4.0"
  ]
}
```

- `semver:^0.2.0` ставит `v0.2.1` и при старте (и раз в 24 часа) переходит на
  новые теги внутри диапазона;
- `#main` следит за веткой; в `muagba-opencode` и `docsys-opencode` main —
  выпущенное состояние (сторож `release_check.py` не даёт ветке уйти вперёд
  тега), поэтому `#main` приносит выпуск, но не даёт выбрать диапазон;
- `#v0.2.1` и точный коммит — навсегда пин, без автообновления;
- голый `github:owner/repo` тоже пин.

Правило для проектов: **выпущенные теги** — диапазоном или `#main` (ветка
стоит на теге версии). Тогда «автообновление» означает «подтянуть выпущенное»,
а не «подтянуть середину правки».

## Манифест маркетплейса

`.claude-plugin/marketplace.json` называет те же два плагина:

```jsonc
{
  "extraKnownMarketplaces": {
    "muagba": {
      "source": {
        "source": "github",
        "repo": "simbioz-team/muagba-marketplace",
        "ref": "main"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "muagba-opencode@muagba": true,
    "docsys-opencode@muagba": true
  }
}
```

Это формат Claude/десктопного маркетплейса. В CLI 2.5.1 он пока не даёт
установки — оставлен как каталог и задел на версии, где маркетплейс станет
источником плагинов.

## Выпуск плагина

1. Выпустить плагин в его репозитории: тег `v<версия>`.
2. Обновить в `.claude-plugin/marketplace.json` поля `version` и `ref`.
3. Закоммитить и запушить этот каталог.
4. Проекты на диапазоне `semver:^X.Y.0` получат новый тег сами; проекты на
   точном теге — после смены строки и перезапуска.
