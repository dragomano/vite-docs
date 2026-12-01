---
title: Доступен Vite 8.4!
author:
  name: The Vite Team
date: 2026-11-26
sidebar: false
head:
  - - meta
    - property: og:type
      content: website
  - - meta
    - property: og:title
      content: Анонс Vite 8.4
  - - meta
    - property: og:image
      content: https://vite-docs.ru/og-image-announcing-vite8-4.webp
  - - meta
    - property: og:url
      content: https://vite-docs.ru/blog/announcing-vite8-4
  - - meta
    - property: og:description
      content: Анонс выпуска Vite 8.4
  - - meta
    - name: twitter:card
      content: summary_large_image
---

# Релиз Vite 8.4! {#vite-8-4-is-out}

_26 ноября 2026 г._

![Обложка объявления Vite 8.4](/og-image-announcing-vite8-4.webp)

Быстрые ссылки:

- [Документация](/)
- Переводы: [简体中文](https://cn.vite.dev/), [日本語](https://ja.vite.dev/), [Español](https://es.vite.dev/), [한국어](https://ko.vite.dev/), [Deutsch](https://de.vite.dev/)
- [Журнал изменений на GitHub](https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md)

Попробуйте Vite 8.4 онлайн с помощью [vite.new](https://vite.new) или создайте приложение Vite локально с использованием предпочитаемого фреймворка, выполнив `pnpm create vite`. Дополнительную информацию см. в [руководстве по началу работы](/guide/).

Мы приглашаем вас помочь нам в улучшении Vite (присоединившись к более чем [1,3 тыс. контрибьюторам ядра Vite](https://github.com/vitejs/vite/graphs/contributors)), наших зависимостей или плагинов и проектов экосистемы. Подробнее об этом можно узнать в нашем [Руководстве по внесению вклада](https://github.com/vitejs/vite/blob/main/CONTRIBUTING.md). Хороший способ начать — помогать с [разбором новых задач](https://github.com/vitejs/vite/issues), [проверкой пул-реквестов](https://github.com/vitejs/vite/pulls), отправлять PR с тестами по открытым задачам, а также помогать другим в [Обсуждениях](https://github.com/vitejs/vite/discussions) или на [форуме поддержки](https://discord.com/channels/804011606160703521/1019670660856942652) сообщества Vite Land. Если у вас есть вопросы, присоединяйтесь к нашему [сообществу в Discord](https://chat.vite.dev) и общайтесь с нами в канале [#contributing](https://discord.com/channels/804011606160703521/804439875226173480).

Следите за новостями и общайтесь с другими разработчиками, использующими Vite, подписавшись на нас в [Bluesky](https://bsky.app/profile/vite.dev) или [X](https://twitter.com/vite_js).

## Возможности {#features}

### Проверка обслуживания файлов по белому списку {#allow-list-based-file-serve-check}

Проверка обслуживания файлов [`server.fs`](/config/server-options#server-fs-strict) — это механизм безопасности, который запрещает обслуживание файлов на случай, если dev-сервер доступен злоумышленнику. Она была впервые представлена в Vite 2.7 и улучшалась на протяжении всех этих лет. Проверка основывалась на подходе с чёрным списком, при котором вы и Vite должны были перечислять чувствительные файлы. Изначально это имело смысл, поскольку одной из особенностей Vite является наличие неявных точек входа.

Из-за природы подхода с чёрным списком нам приходилось устранять обходы, эксплуатирующие особенности файловой системы и разбора HTTP. Мы патчили подход с чёрным списком, чтобы минимизировать поломки в экосистеме, но, учитывая, что число атак растёт, Vite 8.4 вводит более строгую проверку по белому списку. Добавлен параметр `server.fs.strict: 'extended'`, который также применяет проверки к модулям, загружаемым плагинами, а Vite теперь регистрирует в белом списке ссылающиеся модули не только через `import`, но и другими способами, например через `url()` в CSS.

Комбинируя `server.fs.strict: 'extended'` с `server.fs.allow: []`, вы можете включить подход на основе белого списка. Он будет разрешать только файлы, на которые ссылается точка входа, включая транзитивные ссылки. Мы планируем перейти на этот подход по умолчанию в следующем мажорном релизе.

Если плагин генерирует модуль, который ссылается на ресурс не через `import`, он может вызвать [`this.environment.addSafeModule`](/guide/api-environment-plugins#registering-safe-modules), чтобы пользователям не приходилось добавлять этот модуль в `server.fs.allow`.

### Повторный запрос динамических импортов {#refetching-dynamic-imports}

[Спецификация HTML была обновлена](https://github.com/whatwg/html/pull/10327) в июле, чтобы браузеры могли повторять неудачные запросы модулей для динамических импортов. Новое поведение реализовано в Chrome 156+, Firefox 155+ и Safari Technology Preview 252. Vite 8.4 улучшает вспомогательную функцию предзагрузки для динамических импортов, чтобы CSS динамического чанка запрашивался заново при повторном выполнении динамического импорта.

```js
export const onClick = async () => {
  // До: этот импорт выбрасывал ошибку,
  //     если запрос не удавался даже при втором клике
  //
  // После: импорт завершается успешно, если запрос при втором
  //        клике успешен, даже если первый запрос не удался
  //        (если это поддерживается браузером)
  const SuccessComponent = await import('./Success.ts')
  render(SuccessComponent)
}
```

### Импорты подпутей в CSS `url()` {#subpath-imports-in-css-url}

Хотя Vite уже давно поддерживает [импорты подпутей](https://nodejs.org/docs/latest-v26.x/api/packages.html#subpath-imports), для CSS `url()` они не поддерживались. Это было связано с конфликтом с хеш-URL.

Теперь Vite пытается разрешить ссылку как импорт подпути, а если разрешение не удалось, использует исходный хеш-URL.

Теперь мы рекомендуем использовать импорты подпутей вместо [`resolve.alias`](/config/shared-options#resolve-alias) или [путей из tsconfig](/config/shared-options#resolve-tsconfigpaths), поскольку они поддерживаются Node.js и TypeScript.

### Определение дублирующихся процессов CLI {#duplicate-cli-process-detection}

Теперь Vite определяет дублирующиеся процессы CLI. Если во время работы dev-сервера вы запустите другой dev-сервер для того же проекта с аналогичными параметрами, Vite завершится с сообщением об ошибке, чтобы не запустить один и тот же проект дважды:

```
Found another Vite dev process for this project at http://localhost:5173/ (PID 12345).
Pass --bypass-lock to bypass this check.
```

### Импорт в фазе source для Wasm {#wasm-source-phase-import}

[Импорт в фазе source](https://github.com/tc39/proposal-source-phase-imports) для Wasm теперь поддерживается в Vite. Теперь вы можете импортировать wasm-файлы с помощью импортов в фазе source и получать значение `WebAssembly.Module`:

```ts
import source mod from './mod.wasm'

const instance = await WebAssembly.instantiate(mod, {
  './imports.js': { someFunc: () => {} },
})
```

Поддержка появится в TypeScript 7.1, который сейчас находится в [бета-версии](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/). Как только TypeScript 7.1 станет стабильным, мы будем рекомендовать его вместо [специфичной для Vite функции `.wasm?init`](/guide/features#manual-initialization).

Подробнее см. в [руководстве](/guide/features#esm-integration).

### Высокоэкспериментальный режим разработки со сборкой для SSR {#highly-experimental-bundled-dev-mode-for-ssr}

Теперь доступна высокоэкспериментальная поддержка режима разработки со сборкой для SSR. Это фундамент для поддержки режима разработки со сборкой в метафреймворках. Мы продолжим работать над ней.

## Другие изменения {#other-changes}

См. [журнал изменений](https://github.com/vitejs/vite/blob/v8.4.0/packages/vite/CHANGELOG.md), чтобы узнать о других возможностях и исправлениях ошибок.

## Благодарности {#acknowledgments}

Vite 8.4 стал возможен благодаря нашему сообществу участников, сопровождающим проектов экосистемы и [команде Vite](/team). Разработка Vite ведётся компанией [VoidZero](https://voidzero.dev) в партнёрстве с [Bolt](https://bolt.new/) и [Nuxt Labs](https://nuxtlabs.com/). Мы также хотим поблагодарить наших спонсоров на [GitHub Sponsors Vite](https://github.com/sponsors/vitejs) и [Open Collective Vite](https://opencollective.com/vite).
