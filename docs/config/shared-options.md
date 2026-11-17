# Общие параметры {#shared-options}

Если не указано иное, параметры, описанные в этом разделе, применяются ко всем процессам разработки, сборки и режима предварительного просмотра.

## root

- **Тип:** `string`
- **По умолчанию:** `process.cwd()`

Корневая директория проекта (где находится `index.html`). Может быть абсолютным путём или путём относительно текущей рабочей директории.

Смотрите [Корень проекта](/guide/#index-html-and-project-root) для получения дополнительной информации.

## base

- **Тип:** `string`
- **По умолчанию:** `/`
- **Связано:** [`server.origin`](/config/server-options.md#server-origin)

Базовый публичный путь при обслуживании в режиме разработки или продакшена. Допустимые значения включают:

- Абсолютный путь URL, например, `/foo/`
- Полный URL, например, `https://bar.com/foo/` (часть происхождения не будет использоваться в режиме разработки, поэтому значение будет таким же, как `/foo/`)
- Пустая строка или `./` (для встроенного развёртывания)

Смотрите [Публичный базовый путь](/guide/build#public-base-path) для получения дополнительной информации.

## mode

- **Тип:** `string`
- **По умолчанию:** `'development'` для просмотра, `'production'` для сборки

Указание этого в конфигурации переопределит режим по умолчанию как режимов **просмотра и сборки**. Это значение также может быть переопределено через командную строку с помощью опции `--mode`.

Смотрите [Переменные окружения и режимы](/guide/env-and-mode) для получения дополнительной информации.

## input <NonInheritBadge />

- **Тип:** `string | string[] | { [entryAlias: string]: string }`

Точки входа вашего приложения, разрешаемые относительно корня проекта. Это значение используется по умолчанию для [`build.rolldownOptions.input`](/config/build-options#build-rolldownoptions), [`build.lib.entry`](/config/build-options#build-lib), [`build.ssr`](/config/build-options#build-ssr) (если установлено значение `true`) и [`optimizeDeps.entries`](/config/dep-optimization-options#optimizedeps-entries), если они не заданы явно.

Это полезно, когда ваше приложение не использует `index.html` в качестве точки входа, поскольку в таком случае достаточно объявить точку входа один раз, вместо того чтобы повторять её во всех перечисленных выше параметрах.

```js twoslash [vite.config.js]
import { defineConfig } from 'vite'

export default defineConfig({
  input: 'src/main.ts',
})
```

## define

- **Тип:** `Record<string, any>`

Определите замены глобальных констант. Записи будут определены как глобальные во время разработки и статически заменены во время сборки.

Vite использует [функцию `define` от Oxc](https://oxc.rs/docs/guide/usage/transformer/global-variable-replacement#define) для выполнения замен, поэтому выражения значений должны быть строкой, содержащей значение, сериализуемое в JSON (null, boolean, number, string, array или object), или единственным идентификатором. Для нестроковых значений Vite автоматически преобразует их в строку с помощью `JSON.stringify`.

**Пример:**

```js
export default defineConfig({
  define: {
    __APP_VERSION__: JSON.stringify('v1.0.0'),
    __API_URL__: 'window.__backend_api_url'
  }
})
```

::: tip ПРИМЕЧАНИЕ
Для пользователей TypeScript убедитесь, что вы добавили объявления типов в файл `vite-env.d.ts`, чтобы получить проверку типов и интеллектуальные подсказки.

Пример:

```ts
// vite-env.d.ts
declare const __APP_VERSION__: string
```

:::

## plugins

- **Тип:** `(Plugin | Plugin[] | Promise<Plugin | Plugin[]>)[]`

Массив плагинов для использования. Ложные плагины игнорируются, а массивы плагинов упрощаются. Если возвращается `Promise` (обещание), он будет разрешен перед выполнением. См. [Plugin API](/guide/api-plugin) для получения дополнительной информации о плагинах Vite.

## publicDir

- **Тип:** `string | false`
- **По умолчанию:** `"public"`

Директория для обслуживания в качестве обычных статических ресурсов. Файлы в этой директории обслуживаются по адресу `/` во время разработки и копируются в корень `outDir` во время сборки, и всегда обслуживаются или копируются без преобразования. Значение может быть либо абсолютным путём к файловой системе, либо путём относительно корня проекта.

Определение `publicDir` как `false` отключает эту функцию.

Смотрите [Директория `public`](/guide/assets#the-public-directory) для получения дополнительной информации.

## cacheDir

- **Тип:** `string`
- **По умолчанию:** `"node_modules/.vite"`

Директория для сохранения файлов кэша. Файлы в этой директории — это предварительно упакованные зависимости или другие файлы кэша, сгенерированные Vite, которые могут улучшить производительность. Вы можете использовать флаг `--force` или вручную удалить директорию, чтобы регенерировать файлы кэша. Значение может быть либо абсолютным путём к файловой системе, либо путём относительно корня проекта. По умолчанию используется `.vite`, если файл `package.json` не обнаружен.

## resolve.alias

- **Тип:**
  `Record<string, string> | Array<{ find: string | RegExp, replacement: string }>`

Определяет алиасы, используемые для замены значений в операторах `import` или `require`. Это работает аналогично [`@rollup/plugin-alias`](https://github.com/rollup/plugins/tree/master/packages/alias).

Порядок записей важен, поскольку сначала применяются первые определённые правила.

При создании алиасов для путей файловой системы всегда используйте абсолютные пути. Относительные значения алиасов будут использоваться как есть и не будут преобразованы в пути файловой системы.

Более сложное пользовательское преобразование можно настроить с помощью [плагинов](/guide/api-plugin).

::: warning Использование с SSR
Если вы настроили алиасы для [экстернализованных зависимостей SSR](/guide/ssr.md#ssr-externals), вы можете захотеть создать алиасы для фактических пакетов `node_modules`. Как [Yarn](https://classic.yarnpkg.com/en/docs/cli/add/#toc-yarn-add-alias), так и [pnpm](https://pnpm.io/aliases/) поддерживают создание алиасов через префикс `npm:`.
:::

### Формат объекта (`Record<string, string>`) {#object-format-record-string-string}

Формат объекта позволяет указывать алиасы как ключ, а соответствующее значение — как фактическое значение импорта. Например:

```js
resolve: {
  alias: {
    utils: '../../../utils',
    'batman-1.0.0': './joker-1.5.0'
  }
}
```

### Формат массива (`Array<{ find: string | RegExp, replacement: string }>`) {#array-format-array-find-string-regexp-replacement-string-customresolver-resolverfunction-resolverobject}

Формат массива позволяет указывать псевдонимы как объекты, что полезно для сложных пар ключ/значение.

```js
resolve: {
  alias: [
    { find: 'utils', replacement: '../../../utils' },
    { find: 'batman-1.0.0', replacement: './joker-1.5.0' },
  ]
}
```

Когда `find` является регулярным выражением, `replacement` может использовать [шаблоны замены](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace#specifying_a_string_as_the_replacement), такие как `$1`. Например, для удаления расширений можно использовать шаблон вроде следующего:

```js
{ find:/^(.*)\.js$/, replacement: '$1.alias' }
```

## resolve.dedupe

- **Тип:** `string[]`

Если у вас есть дублированные копии одной и той же зависимости в вашем приложении (вероятно, из-за подъёма или связанных пакетов в монорепозиториях), используйте эту опцию, чтобы принудить Vite всегда разрешать указанные зависимости к одной и той же копии (из корня проекта).

:::warning SSR + ESM
Для сборок SSR дедупликация не работает для выходных данных сборки ESM, настроенных с помощью `build.rolldownOptions.output`. Обходным решением является использование выходных данных сборки CJS, пока ESM не получит лучшую поддержку плагинов для загрузки модулей.
:::

## resolve.conditions <NonInheritBadge />

- **Тип:** `string[]`
- **По умолчанию:** `['module', 'browser', 'development|production']` (`defaultClientConditions`)

Дополнительные разрешённые условия при разрешении [условных экспортов](https://nodejs.org/api/packages.html#packages_conditional_exports) из пакета.

Пакет с условными экспортами может иметь следующее поле `exports` в своем `package.json`:

```json
{
  "exports": {
    ".": {
      "import": "./index.mjs",
      "require": "./index.js"
    }
  }
}
```

Здесь `import` и `require` являются «условиями». Условия могут быть вложенными и должны указываться от наиболее специфичных к наименее специфичным.

`development|production` — это специальное значение, которое заменяется на `production` или `development` в зависимости от значения `process.env.NODE_ENV`. Оно заменяется на `production`, когда `process.env.NODE_ENV === 'production'`, и на `development` в противном случае.

Обратите внимание, что условия `import`, `require`, `default` всегда применяются, если требования выполнены.

Кроме того, условие `style` применяется при разрешении импортов стилей, например `@import 'my-library'`. Для некоторых CSS-препроцессоров также применяются соответствующие им условия, то есть `sass` для Sass и `less` для Less.

## resolve.mainFields <NonInheritBadge />

- **Тип:** `string[]`
- **По умолчанию:** `['browser', 'module', 'jsnext:main', 'jsnext']` (`defaultClientMainFields`)

Список полей в `package.json`, которые будут проверяться при разрешении точки входа пакета. Обратите внимание, что это имеет меньший приоритет, чем условные экспорты, разрешённые из поля `exports`: если точка входа успешно разрешена из `exports`, поле main будет проигнорировано.

## resolve.extensions

- **Тип:** `string[]`
- **По умолчанию:** `['.mjs', '.js', '.mts', '.ts', '.jsx', '.tsx', '.json']`

Список расширений файлов, которые будут проверяться для импортов, опускающих расширения. Обратите внимание, что **не рекомендуется** опускать расширения для пользовательских типов импорта (например, `.vue`), так как это может повлиять на поддержку в IDE и типах.

## resolve.preserveSymlinks

- **Тип:** `boolean`
- **По умолчанию:** `false`

Включение этой настройки заставляет Vite определять идентичность файла по исходному пути файла (т. е. пути без учёта символических ссылок), а не по реальному пути файла (т. е. пути с учётом символических ссылок).

- **Связано:** [esbuild#preserve-symlinks](https://esbuild.github.io/api/#preserve-symlinks), [webpack#resolve.symlinks](https://webpack.js.org/configuration/resolve/#resolvesymlinks)

## resolve.tsconfigPaths

- **Тип:** `boolean`
- **По умолчанию:** `false`

Включает функцию разрешения путей из tsconfig. Опция `paths` в `tsconfig.json` будет использоваться для разрешения импортов. Подробности см. в разделе [Возможности](/guide/features.md#paths).

`paths` применяется только к файлу, который сопоставлен с `tsconfig.json` через его параметры `files` или `include`. Файлы с нестандартными для JS расширениями необходимо явно указывать в них, поскольку обычное значение `include` вроде `"src"` или `"**/*"` соответствует только расширениям TS/JS, что соответствует поведению TypeScript. Например, чтобы использовать алиас `paths` внутри CSS-файла (`@import '@/foo.css'`), укажите эти файлы в `files` или добавьте явное расширение в `include`:

```json [tsconfig.json]
{
  "include": ["src", "src/**/*.css", "src/**/*.scss"]
}
```

::: warning Less не поддерживается
`resolve.tsconfigPaths` не применяется внутри файлов `.less`. Less передаёт Vite только директорию импортирующего файла, а не сам файл, поэтому Vite не может найти соответствующий ему `tsconfig.json`. Используйте относительный путь или [`resolve.alias`](#resolve-alias) для `@import` в Less.
:::

## html.cspNonce

- **Тип:** `string`
- **Связано:** [Политика безопасности контента (CSP)](/guide/features#content-security-policy-csp)

Заполнитель значения `nonce`, который будет использоваться при генерации тегов script / style. Установка этого значения также создаст мета-тег с значением `nonce`.

## html.additionalAssetSources

- **Тип:** `Record<string, HtmlAssetSource>`

```ts
interface HtmlAssetSource {
  srcAttributes?: string[]
  srcsetAttributes?: string[]
  filter?: (data: {
    key: string
    value: string
    attributes: Record<string, string>
  }) => boolean
}
```

Определите дополнительные HTML-элементы и атрибуты, которые следует рассматривать как источники ресурсов. Это расширяет встроенный список, включающий стандартные элементы, такие как `<img src>`, `<video src>`, `<link href>` и т. д.

Это полезно при использовании пользовательских веб-компонентов или нестандартных атрибутов (например, `data-*`), которые ссылаются на ресурсы.

**Пример:**

```js
export default defineConfig({
  html: {
    additionalAssetSources: {
      // Пользовательский веб-компонент
      'html-import': { srcAttributes: ['src'] },
      // Добавление data-* атрибутов к существующему элементу
      img: { srcAttributes: ['data-src-dark', 'data-src-light'] },
      // С форматом srcset
      'my-picture': { srcsetAttributes: ['data-srcset'] },
      // С фильтрующей функцией
      'my-component': {
        srcAttributes: ['asset'],
        filter: ({ attributes }) => attributes.type === 'image',
      },
    },
  },
})
```

## css.modules

- **Тип:**
  ```ts
  interface CSSModulesOptions {
    getJSON?: (
      cssFileName: string,
      json: Record<string, string>,
      outputFileName: string
    ) => void
    scopeBehaviour?: 'global' | 'local'
    globalModulePaths?: RegExp[]
    exportGlobals?: boolean
    generateScopedName?:
      | string
      | ((name: string, filename: string, css: string) => string)
    hashPrefix?: string
    /**
     * по умолчанию: undefined
     */
    localsConvention?:
      | 'camelCase'
      | 'camelCaseOnly'
      | 'dashes'
      | 'dashesOnly'
      | ((
          originalClassName: string,
          generatedClassName: string,
          inputFile: string
        ) => string)
  }
  ```

Настройте поведение CSS-модулей. Опции передаются в [postcss-modules](https://github.com/css-modules/postcss-modules).

Эта опция не имеет эффекта при использовании [Lightning CSS](../guide/features.md#lightning-css). Если включено, следует использовать [`css.lightningcss.cssModules`](https://lightningcss.dev/css-modules.html) вместо этого.

## css.postcss

- **Тип:** `string | (postcss.ProcessOptions & { plugins?: postcss.AcceptedPlugin[] })`

Встроенная конфигурация PostCSS или пользовательская директория для поиска конфигурации PostCSS (по умолчанию — корень проекта).

Для встроенной конфигурации PostCSS ожидается такой же формат, как в `postcss.config.js`. Однако для свойства `plugins` можно использовать только [формат массива](https://github.com/postcss/postcss-load-config/blob/main/README.md#array).

Поиск выполняется с помощью [postcss-load-config](https://github.com/postcss/postcss-load-config), и загружаются только поддерживаемые имена файлов конфигурации. Конфигурационные файлы вне корня рабочего пространства (или [корня проекта](/guide/#index-html-and-project-root), если рабочее пространство не найдено) по умолчанию не ищутся. При необходимости вы можете указать пользовательский путь вне корня для загрузки конкретного конфигурационного файла.

Обратите внимание, что если предоставлена встроенная конфигурация, Vite не будет искать другие источники конфигурации PostCSS.

## css.preprocessorOptions

- **Тип:** `Record<string, object>`

Укажите параметры, которые будут переданы CSS-препроцессорам. Расширения файлов используются в качестве ключей для параметров. Поддерживаемые параметры для каждого препроцессора можно найти в их соответствующей документации:

- `sass`/`scss`:
  - Использует `sass-embedded`, если установлен, в противном случае `sass`. Для достижения наилучшей производительности рекомендуется установить пакет `sass-embedded`.
  - [Опции](https://sass-lang.com/documentation/js-api/interfaces/stringoptions/)
- `less`: [Опции](https://lesscss.org/usage/#less-options).
- `styl`/`stylus`: Поддерживается только [`define`](https://stylus-lang.com/docs/js.html#define-name-node), который можно передать в виде объекта.

**Пример:**

```js
export default defineConfig({
  css: {
    preprocessorOptions: {
      less: {
        math: 'parens-division'
      },
      styl: {
        define: {
          $specialColor: new stylus.nodes.RGBA(51, 197, 255, 1)
        }
      },
      scss: {
        importers: [
          // ...
        ]
      }
    }
  }
})
```

### css.preprocessorOptions[extension].additionalData

- **Тип:** `string | ((source: string, filename: string) => (string | { content: string; map?: SourceMap }))`

Эта опция может быть использована для внедрения дополнительного кода в каждое содержимое стиля. Обратите внимание, что если вы включаете фактические стили, а не только переменные, эти стили будут дублироваться в финальной сборке.

**Пример:**

```js
export default defineConfig({
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `$injectedColor: orange;`
      }
    }
  }
})
```

::: tip Импорт файлов
Поскольку один и тот же код добавляется в начало файлов в разных директориях, относительные пути не будут корректно разрешаться. Используйте абсолютные пути или [алиасы](#resolve-alias).
:::

## css.preprocessorMaxWorkers

- **Тип:** `number | true`
- **По умолчанию:** `true`

Определяет максимальное количество потоков, которые могут использовать препроцессоры CSS. Если указано `true`, это означает использование всех процессоров минус один. Если установить значение `0`, Vite не будет создавать дополнительные потоки и выполнит препроцессоры в основном потоке.

В зависимости от настроек препроцессора Vite может запускать препроцессоры в основном потоке, даже если эта опция не установлена в `0`.

## dev.sourcemap

- **Экспериментально:** [Оставить отзыв на `dev.sourcemap.css`](https://github.com/vitejs/vite/discussions/13845)
- **Тип:** `boolean | { js?: boolean; css?: boolean }`
- **По умолчанию:** `{ js: true, css: false }`

Включать ли карты источников во время разработки.

Если задать `dev.sourcemap` значение `boolean`, карты источников будут включены и для JS, и для CSS.

## css.transformer

- **Экспериментально:** [Оставить отзыв](https://github.com/vitejs/vite/discussions/13835)
- **Тип:** `'postcss' | 'lightningcss'`
- **По умолчанию:** `'postcss'`

Выбирает движок, используемый для обработки CSS. Ознакомьтесь с [Lightning CSS](../guide/features.md#lightning-css) для получения дополнительной информации.

::: info Дублирующиеся `@import`
Обратите внимание, что postcss (postcss-import) имеет другое поведение с дублирующимися `@import` по сравнению с браузерами. См. [postcss/postcss-import#462](https://github.com/postcss/postcss-import/issues/462).
:::

## css.lightningcss

- **Экспериментально:** [Оставить отзыв](https://github.com/vitejs/vite/discussions/13835)
- **Тип:**

```js
import type {
  CSSModulesConfig,
  Drafts,
  Features,
  NonStandard,
  PseudoClasses,
  Targets
} from 'lightningcss'
```

```js
{
  targets?: Targets
  include?: Features
  exclude?: Features
  drafts?: Drafts
  nonStandard?: NonStandard
  pseudoClasses?: PseudoClasses
  unusedSymbols?: string[]
  cssModules?: CSSModulesConfig,
  // ...
}
```

Настраивает Lightning CSS. Полные параметры трансформации можно найти в [репозитории Lightning CSS](https://github.com/parcel-bundler/lightningcss/blob/master/node/index.d.ts).

## json.namedExports

- **Тип:** `boolean`
- **По умолчанию:** `true`

Поддерживать ли именованные импорты из файлов `.json`.

## json.stringify

- **Тип:** `boolean | 'auto'`
- **По умолчанию:** `'auto'`

Если установлено значение `true`, импортированный JSON будет преобразован в `export default JSON.parse("...")`, что значительно более производительно, чем литералы объектов, особенно когда файл JSON большой.

Если установлено значение `'auto'`, данные будут сериализованы в строку только в том случае, если [они весят больше 10 КБ](https://v8.dev/blog/cost-of-javascript-2019#json:~:text=A%20good%20rule%20of%20thumb%20is%20to%20apply%20this%20technique%20for%20objects%20of%2010%20kB%20or%20larger).

## oxc

- **Тип:** `OxcOptions | false`

`OxcOptions` расширяет [опции трансформера Oxc](https://oxc.rs/docs/guide/usage/transformer). Наиболее распространённый сценарий использования — настройка обработки JSX:

```js
export default defineConfig({
  oxc: {
    jsx: {
      runtime: 'classic',
      pragma: 'h',
      pragmaFrag: 'Fragment',
    },
  },
})
```

По умолчанию трансформация с помощью Oxc применяется к файлам с расширениями `ts`, `jsx` и `tsx`. Вы можете настроить это поведение с помощью опций `oxc.include` и `oxc.exclude`. Значением может быть регулярное выражение, шаблон [picomatch](https://github.com/micromatch/picomatch#globbing-features) или массив таких значений.

Кроме того, с помощью `oxc.jsxInject` можно автоматически добавлять импорты вспомогательных функций JSX во все файлы, которые обрабатываются Oxc:

```js
export default defineConfig({
  oxc: {
    jsxInject: `import React from 'react'`,
  },
})
```

Установите в `false`, чтобы отключить трансформацию с помощью Oxc.

## esbuild

- **Тип:** `ESBuildOptions | false`
- **Устарело**

Эта опция внутренне преобразована в опцию `oxc`. Используйте вместо неё опцию `oxc`.

## assetsInclude

- **Тип:** `string | RegExp | (string | RegExp)[]`
- **Связано:** [Обработка статических ресурсов](/guide/assets)

Укажите дополнительные [шаблоны picomatch](https://github.com/micromatch/picomatch#globbing-features), которые будут рассматриваться как статические ресурсы, чтобы:

- Они были исключены из конвейера трансформации плагина, когда на них ссылаются из HTML или когда они запрашиваются напрямую через `fetch` или XHR.

- Импортирование их из JS вернёт строку их разрешённого URL (это можно переопределить, если у вас есть плагин с `enforce: 'pre'`, чтобы обрабатывать тип ресурса иначе).

Список встроенных типов ресурсов можно найти [здесь](https://github.com/vitejs/vite/blob/main/packages/vite/src/node/constants.ts).

**Пример:**

```js
export default defineConfig({
  assetsInclude: ['**/*.gltf']
})
```

## logLevel

- **Тип:** `'info' | 'warn' | 'error' | 'silent'`

Настройте уровень подробности вывода в консоль. По умолчанию установлено значение `'info'`.

## customLogger

- **Тип:**
  ```ts
  interface Logger {
    info(msg: string, options?: LogOptions): void
    warn(msg: string, options?: LogOptions): void
    warnOnce(msg: string, options?: LogOptions): void
    error(msg: string, options?: LogErrorOptions): void
    clearScreen(type: LogType): void
    hasErrorLogged(error: Error | RollupError): boolean
    hasWarned: boolean
  }
  ```

Используйте пользовательский логгер для записи сообщений. Вы можете использовать API Vite `createLogger`, чтобы получить логгер по умолчанию и настроить его, например, изменить сообщение или отфильтровать определённые предупреждения.

```ts twoslash
import { createLogger, defineConfig } from 'vite'

const logger = createLogger()
const loggerWarn = logger.warn

logger.warn = (msg, options) => {
  // Игнорировать предупреждение о пустых CSS-файлах
  if (msg.includes('vite:css') && msg.includes(' is empty')) return
  loggerWarn(msg, options)
}

export default defineConfig({
  customLogger: logger
})
```

## clearScreen

- **Тип:** `boolean`
- **По умолчанию:** `true`

Установите значение `false`, чтобы предотвратить очистку экрана терминала Vite при записи определённых сообщений. Через командную строку используйте `--clearScreen false`.

## envDir

- **Тип:** `string | false`
- **По умолчанию:** `root`

Директория, из которой загружаются файлы `.env`. Может быть абсолютным путём или путём относительно корня проекта. `false` отключит загрузку файла `.env`.

Смотрите [здесь](/guide/env-and-mode#env-files) для получения дополнительной информации о файлах окружения.

## envPrefix

- **Тип:** `string | string[]`
- **По умолчанию:** `VITE_`

Переменные окружения, начинающиеся с `envPrefix`, будут доступны в вашем клиентском исходном коде через `import.meta.env`.

:::warning ЗАМЕТКИ ПО БЕЗОПАСНОСТИ
`envPrefix` не должен быть установлен в `''`, так как это приведёт к раскрытию всех ваших переменных окружения и может вызвать неожиданное утечку конфиденциальной информации. Vite выдаст ошибку при обнаружении `''`.

Если вы хотите раскрыть переменную без префикса, вы можете использовать [define](#define) для её экспонирования:

```js
define: {
  'import.meta.env.ENV_VARIABLE': JSON.stringify(process.env.ENV_VARIABLE)
}
```

:::

## appType

- **Тип:** `'spa' | 'mpa' | 'custom'`
- **По умолчанию:** `'spa'`

Независимо от того, является ли ваше приложение одностраничным приложением (SPA), [многостраничным приложением (MPA)](../guide/build#multi-page-app) или пользовательским приложением (SSR и фреймворки с пользовательской обработкой HTML):

- `'spa'`: включите HTML-мидлвары и используйте резервное копирование SPA. Настройте [sirv](https://github.com/lukeed/sirv) с `single: true` в режиме предварительного просмотра
- `'mpa'`: включите HTML-мидлвары
- `'custom'`: не включайте HTML-мидлвары

Узнайте больше в [руководстве по SSR](/guide/ssr#vite-cli) Vite. Связано: [`server.middlewareMode`](./server-options#server-middlewaremode).

## devtools

- **Экспериментально:** [Оставить отзыв](https://github.com/vitejs/devtools/discussions)
- **Тип:** `boolean` | `DevToolsConfig`
- **По умолчанию:** `false`

Включает интеграцию с DevTools для проверки dev-сервера и анализа сборок.

Убедитесь, что `@vitejs/devtools` установлен как зависимость. Установите `@vitejs/devtools-vite` для проверки dev-сервера Vite и `@vitejs/devtools-rolldown` для анализа сборок. По умолчанию DevTools запускается как для `serve`, так и для `build`; используйте `apply`, чтобы ограничить его работу одной из этих команд.

Хуки `config` плагинов не могут изменять параметр `devtools`. Задавайте его непосредственно в пользовательской конфигурации.

После установки `@vitejs/devtools` предоставляет определения типов для этого параметра:

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  devtools: {
    apply: 'serve',
  },
})
```

Подробнее смотрите в репозитории [Vite DevTools](https://github.com/vitejs/devtools).

## tsconfig

- **Тип:** `string`

Путь к файлу конфигурации TypeScript, используемому Vite. Относительные пути разрешаются относительно [`root`](#root) проекта.

Если этот параметр не задан, Vite для каждого файла ищет ближайший подходящий `tsconfig.json`. Подробнее см. в разделе [Параметры компилятора TypeScript](/guide/features#typescript-compiler-options).

::: warning Рекомендуется автоматическое обнаружение
Задавать этот параметр не рекомендуется, поскольку он отключает определение `tsconfig` для каждого файла, выполняемое Vite в соответствии с логикой сервера языка TypeScript. Вместо этого размещайте `tsconfig.json` рядом с файлами, для которых он предназначен, и используйте TypeScript [`references`](https://www.typescriptlang.org/tsconfig/#references) при работе с несколькими проектами.

Если задача заключается в переназначении импортов, используйте [`resolve.alias`](#resolve-alias) или поля `imports` и `exports` в `package.json`, а не выбирайте `tsconfig` исключительно ради [`compilerOptions.paths`](https://www.typescriptlang.org/tsconfig/#paths). Используйте этот параметр только в случаях, когда автоматическое обнаружение не позволяет определить нужную конфигурацию.
:::

## future

- **Тип:** `Record<string, 'warn' | undefined>`
- **Связано:** [Критические изменения](/changes/)

Включите будущие критические изменения, чтобы подготовиться к плавному переходу на следующую основную версию Vite. Список может быть обновлён, добавлен или удалён в любое время по мере разработки новых функций.

Смотрите страницу [Критические изменения](/changes/) для получения подробной информации о возможных опциях.
