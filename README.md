# Nuxt Custom Starter

Готовый шаблон фронтенд-проекта. Разворачивается **одной командой** через официальный
механизм Nuxt — [`create nuxt`](https://nuxt.com/docs/4.x/api/commands/init) (giget),
как и другие стартовые шаблоны Nuxt.

## Что внутри

| Стек               | Версия                                                                 |
| ------------------ | ---------------------------------------------------------------------- |
| Nuxt               | `^4.7` с `future.compatibilityVersion: 5` (дефолты Nuxt 5)             |
| Nuxt UI + Tailwind | `@nuxt/ui ^4`, `tailwindcss ^4` (CSS-first, `@import '@nuxt/ui'`)      |
| TypeScript         | `^7`, typecheck через Vite+ (tsgolint)                                 |
| Vite+ (`vp`)       | lint (Oxlint + Nuxt-правила), format (Oxfmt), typecheck, тесты, задачи |
| Пакетный менеджер  | Bun (`bun.lock`, `packageManager`, `devEngines`)                       |
| Nitro preset       | `bun`                                                                  |
| AI-агенты          | `AGENTS.md`, `skills` CLI (skill `modern-web-guidance` из npm)         |

```
app/                 # приложение: app.vue, pages/, assets/css/main.css
server/              # Nitro-роуты (API)
public/              # статика
nuxt.config.ts       # Nuxt/Nitro
vite.config.ts       # Vite+: lint / fmt / test / задачи
opencode.json.example# пример MCP-конфига OpenCode (nuxt, nuxt-ui)
```

## Развёртывание нового проекта — одна команда

Нужен установленный [Bun](https://bun.sh) (≥ 1.4.5).

```bash
bun create nuxt my-app --template github:Semdevmaster/nuxt-custom-starter --gitInit
```

Через npm (флаги — после `--`):

```bash
npm create nuxt@latest my-app -- --template github:Semdevmaster/nuxt-custom-starter --gitInit
```

> Префикс `github:` обязателен: без него `create nuxt` ищет имя шаблона в официальном
> реестре стартеров Nuxt (`nuxt/starter/templates`). Это синтаксис [giget](https://github.com/unjs/giget):
> работают также `gitlab:`, `bitbucket:`, ссылка на ветку/тег и подпапка —
> `github:user/repo#v1.0.0`, `github:user/repo#main:docs`.

> giget по умолчанию берёт ветку **`main`**. Если в репозитории основная ветка `master`,
> напишите `...nuxt-custom-starter#master` или один раз переименуйте ветку в `main`
> (GitHub → Settings → Branches → Default branch), чтобы команда работала короткой формой.

Неинтерактивный режим (CI/агенты) — все ответы аргументами:

```bash
bun create nuxt my-app \
  --template github:Semdevmaster/nuxt-custom-starter \
  --packageManager bun \
  --gitInit \
  --no-modules
```

Шаблон сам «пинит» bun (через `bun.lock` и поле `packageManager`), поэтому `create nuxt`
не спрашивает пакетный менеджер. Модулей доустанавливать не нужно — `@nuxt/ui` уже включён
(`--no-modules` просто убирает лишний промпт).

### Что происходит автоматически

1. `create nuxt` скачивает репозиторий через giget (без истории git) и переименовывает
   пакет в `package.json` по имени папки.
2. Устанавливает зависимости (`bun install`).
3. `postinstall` → `nuxt prepare` — генерация типов в `.nuxt/`.
4. `prepare` → `vp config` (настройка Vite+) и синхронизация skills в `.agents/skills/`.
5. `--gitInit` — новый git-репозиторий.

Дальше:

```bash
cd my-app
bun run dev
```

## Альтернативные способы

- **GitHub «Use this template»**: <https://github.com/Semdevmaster/nuxt-custom-starter> →
  _Use this template_ → _Open repository in codespace_ или клон + `bun install`.
  (Включите режим шаблона в Settings → General → «Template repository».)
- **giget напрямую**:

  ```bash
  bunx giget github:Semdevmaster/nuxt-custom-starter my-app
  cd my-app && bun install
  ```

- **Фиксация версии**: giget принимает ref и подпапку —
  `github:Semdevmaster/nuxt-custom-starter#v1.0.0`, `github:Semdevmaster/nuxt-custom-starter#main:docs`.

## Команды

| Команда                       | Действие                                          |
| ----------------------------- | ------------------------------------------------- |
| `bun run dev`                 | `nuxt dev` (dev-сервер)                           |
| `bun run build`               | `nuxt build`                                      |
| `bun run preview`             | предпросмотр production-сборки                    |
| `bun run check` / `check:fix` | `vp check`: Oxfmt + Oxlint + typecheck            |
| `bun run lint` / `lint:fix`   | `vp lint`                                         |
| `bun run fmt`                 | `vp fmt`                                          |
| `bun run test`                | `vp test` (Vitest)                                |
| `bun run validate`            | `nuxt prepare` + `vp check`                       |
| `bun run ci`                  | validate + `nuxt build` (кэш Vite+ tasks)         |
| `bun run skills:sync`         | перелинковка skills из `node_modules` в `.agents` |

## Обновление шаблона

1. Правки коммитятся и пушатся в `main`/`master` этого репозитория.
2. Новые проекты подхватят их автоматически; скачанный ранее кэш giget сбрасывается так:

   ```bash
   rm -rf ~/.cache/giget
   ```

3. Для воспроизводимости можно помечать релизы тегом (`git tag v1.1.0 && git push --tags`)
   и разворачивать через `#v1.1.0`.

## Заметки

- `opencode.json` не версионируется (в нём локальные пути PhpStorm MCP). Скопируйте
  `opencode.json.example` → `opencode.json` и при необходимости добавьте секцию `phpstorm`
  (IDE генерирует её сам при включении MCP-сервера).
- Не коммитятся: `.nuxt/`, `.output/`, `node_modules/`, `.agents/` (симлинки skills,
  пересоздаются `bun run skills:sync`). `skills-lock.json` — коммитить.
- `vue-tsc` намеренно не используется: typecheck идёт через `vp check` (tsgolint, TypeScript 7).
