# @synchra24/app

Документация и руководства: [Synchra24 Docs](https://synchra24.com/docs).

TypeScript SDK для сервисов Synchra.24: внешних приложений, встроенного кода и виджетов в веб-версии и мобильном WebView. Версия пакета — **1.0.1**.

SDK предоставляет методы контекста компании и виджета, темы, переменных сервиса, артефактов и событий. Камера, геолокация, выбор файлов и нативные диалоги доступны через поддерживающее их мобильное приложение.

Версия библиотеки и версия приложения Synchra24 обновляются отдельно. Установка нового пакета не добавляет отсутствующие возможности серверу или мобильному приложению. Встроенный редактор использует свою поставляемую с веб-движком копию SDK.

## Установка и подключение

После публикации версии:

```bash
npm install @synchra24/app@1.0.1
```

Для внешней страницы внутри мобильного приложения:

```ts
import { SynchraApp } from "@synchra24/app";

const synchra = new SynchraApp("SERVICE_TOKEN", {
  responseTimeout: 60_000,
});
```

`SERVICE_TOKEN` — ключ конкретного сервиса, созданного в Synchra24. Подставляйте его из настроек своего приложения. Не используйте вместо него токены входа пользователя или компании, не передавайте ключ в адресе страницы и не выводите в логи.

Для внешней страницы, встроенной в **веб-версию**, задайте точный доверенный origin родительского приложения:

```ts
const synchra = new SynchraApp("SERVICE_TOKEN", {
  hostOrigin: "https://app.synchra24.com",
});
```

`hostOrigin` содержит протокол и домен, при необходимости порт, без пути и завершающего `/`. Например, для локальной проверки — `http://localhost:3000`. SDK отправляет сообщения только этому origin и принимает ответы только от него и родительского окна. Не берите origin из непроверенных параметров страницы; `*` не поддерживается. Эта опция выбирает веб-транспорт: в мобильном WebView создавайте клиент без неё.

Сайт должен разрешать встраивание. В отдельной вкладке веб-мост недоступен. Параметр `responseTimeout` задаёт ожидание ответа в миллисекундах; по умолчанию — 60 секунд.

Во **встроенном редакторе и встроенном виджете** используйте готовый `synchra`, созданный движком. Создавать второй клиент и устанавливать npm-пакет в исходники редактора не требуется.

## Быстрый старт

Пример — тело асинхронной функции запуска внешнего приложения:

```ts
if (!(await synchra.isSynchraIntegrated())) {
  // Покажите сообщение о недоступной интеграции; действия оставьте выключенными.
  return;
}

const provider = await synchra.getProviderContext();
console.log(provider.provider_id);

await synchra.loadVariables();
const settings = synchra.getVariable<{ enabled: boolean }>("settings");
console.log(settings?.enabled);
```

Сначала создайте определение `settings` в настройках сервиса. Набор методов и права проверяет принимающее приложение, а не установленный пакет.

## Среда выполнения и доступность

```ts
const runtime = synchra.getRuntime(); // 'web' | 'mobile', синхронно
const integrated = await synchra.isSynchraIntegrated();
```

`getRuntime()` определяет среду и не проверяет авторизацию. Проверка интеграции безопасно возвращает `false` при недоступном мосте, отклонённом ключе или таймауте. Не определяйте среду самостоятельно по наличию `ReactNativeWebView`: веб-движок использует совместимый транспорт.

| Возможность                                        | Веб                                      | Мобильное приложение                                |
| -------------------------------------------------- | ---------------------------------------- | --------------------------------------------------- |
| Контекст компании, тема                            | Да                                       | Да                                                  |
| Переменные, чтение/обновление артефактов           | При поддержке сервером и наличии доступа | При поддержке мобильным мостом и сервером           |
| Контекст виджета                                   | Встроенные виджеты                       | Виджеты с поддержкой контекста                      |
| Отправка события сервиса                           | При поддержке сервером                   | Пока недоступна                                     |
| Камера, геопозиция, выбор файлов, нативные диалоги | Возвращают признак недоступности         | При поддержке приложением и разрешении пользователя |
| Произвольные запросы к API                         | Не разрешаются автоматически             | Только разрешённые мостом Open API операции         |

В вебе нативные методы возвращают объект `{ runtime: 'web', supported: false, ignored: true }`. Это не успешное получение фотографии, файла или координат. Тип `SynchraNativeResult<T>` отражает оба варианта:

```ts
const qr = await synchra.scanQr();
if ("ignored" in qr) {
  // Покажите собственный веб-интерфейс или сообщение о недоступности.
} else {
  console.log(qr.value);
}
```

## Переменные сервиса

Определения создаются администратором для конкретного сервиса одной компании. Доступны типы `string`, `number`, `boolean`, `json`. SDK не создаёт определения и не меняет их тип.

Во внешнем приложении перед синхронным чтением выполните **один** `await synchra.loadVariables()`. Движок встроенного сервиса предварительно загружает данные своего готового экземпляра самостоятельно.

```ts
await synchra.loadVariables();
const settings = synchra.getVariable<{ enabled: boolean }>("settings");
const info = synchra.getVariableInfo<{ enabled: boolean }>("settings");

try {
  const updated = await synchra.setVariable(
    "settings",
    { enabled: true },
    {
      revision: info.revision,
    },
  );
  console.log(updated.revision);
} catch (error) {
  // Покажите ошибку; после конфликта обновите данные повторным открытием сервиса.
}
```

- `getVariable<T>(name)` возвращает `T | undefined` сразу, без запроса. Незаданное значение — `undefined`; заданный JSON `null` — `null`.
- `getVariableInfo<T>(name)` возвращает копию записи: `name`, `description`, `type`, `value`, `is_set`, `revision`, `updated_at`.
- До загрузки или для неизвестного имени синхронные методы выбрасывают ошибку.
- `setVariable()` возвращает Promise с обновлённой записью и меняет локальный снимок только после успешного ответа. Необязательная `revision` защищает от перезаписи чужого изменения; конфликт возвращается с кодом 409.
- Объекты возвращаются копиями; редактирование объекта само по себе ничего не сохраняет. Кеши разных клиентов независимы. Запоздавший ответ с меньшей ревизией не заменяет новое значение.
- Повторный `loadVariables()` использует загруженный снимок. После ошибки загрузку можно повторить. Изменения из других экземпляров видны при повторном открытии сервиса или создании нового клиента и загрузке его снимка.
- Имя: буква латиницей в начале, далее буквы, цифры, `_`, `.` или `-`, всего до 64 символов. Значение — JSON до 64 КиБ в UTF-8. До 100 определений на сервис.

Значения доступны коду сервиса и сотрудникам с доступом к нему. Не храните здесь секреты, которые нельзя раскрывать этим сотрудникам. Предпросмотр использует тестовые данные; запись в нём не меняет компанию. В магазин передаются определения без значений.

## Артефакты автоматизаций

```ts
const artifact = await synchra.getArtifact<{ enabled: boolean }>(
  "service.settings",
);
console.log(artifact.value, artifact.version);

const updated = await synchra.setArtifact("service.settings", {
  enabled: true,
});
console.log(updated.version);
```

Оба метода возвращают `SynchraArtifact<T>`: `name`, `value`, `version`, `size_bytes`, `created_at`, `updated_at`.

`setArtifact()` заменяет JSON целиком и **обновляет только существующий артефакт**. Он не создаёт отсутствующее имя и сам по себе не запускает автоматизацию. Нужны доступ пользователя, возможность API-интеграции в подписке и право управления интеграциями. Если поддержка ещё отсутствует на сервере или в мобильном приложении, вызов завершится ошибкой.

Имя начинается с латинской буквы и содержит до 128 символов: буквы, цифры, `_`, `.` или `-`. Максимум значения — 1 МиБ JSON в UTF-8. В предпросмотре доступны только добавленные тестовые артефакты; изменения исчезают после его перезапуска.

## События сервиса

Администратор заранее регистрирует и включает событие в настройках сервиса, затем связывает с ним автоматизацию. SDK вызывает существующее событие, не создавая определение или автоматизацию.

```ts
const requestKey = crypto.randomUUID(); // сохраните для повторов этой операции
const result = await synchra.emitEvent(
  "report_ready",
  { report_id: "125" },
  { requestKey },
);

if ("preview" in result) {
  // Предпросмотр: accepted === false, автоматизация не запущена.
} else {
  console.log(result.event_id, result.duplicate);
  // Подтверждение приёма в очередь, а не успешного завершения автоматизации.
}
```

Передавайте **локальное имя** `report_ready`, а не полный код `custom.service_ID.report_ready`. Допустимы строчные латинские буквы, цифры и `_`, первая — буква; всего до 64 символов. Данные — JSON-объект до 32 КиБ.

`requestKey` — 16–128 латинских букв, цифр, `_` или `-`. Для одного действия повторяйте прежние ключ и данные: одинаковый запрос не создаёт повторного события, другие данные с прежним ключом дают 409. Ключ сохраняется не менее 24 часов. Без явного ключа SDK создаёт новый для каждого вызова.

Отключайте кнопку на время отправки и обрабатывайте ошибки доступа, 409, 429 и временную недоступность. Не запускайте событие при каждом рендере. Сейчас метод поддержан только веб-мостом; на мобильном устройстве SDK сразу возвращает ошибку без отправки запроса. Предпросмотр возвращает `{ preview: true, accepted: false, message }`.

## Контекст виджета

```ts
const context = await synchra.getWidgetContext();
console.log(context?.placement, context?.entity.id);

const unsubscribe = synchra.onWidgetContextChange((next) => {
  console.log(next?.data);
});
// При размонтировании:
unsubscribe();
```

В обычном сервисе с поддержкой этого метода результат — `null`. В виджете — `SynchraWidgetContext<T>`:

```ts
{
  version: 1,
  placement: 'task',
  provider_id: '108',
  entity: { type: 'task', id: '42' },
  data: { title: 'Проверить оборудование', status: 'in_progress' },
}
```

Размещения: `dashboard`, `task`, `incident`, `document`, `field_visit`, `visit`, `journal`, `report`, `control_employee`, `control`. ID компании и записи в оболочке — строки. Для сотрудника `entity.type` равен `employee`. Поля `data` зависят от карточки и платформы; проверяйте их наличие. Контекст не заменяет серверную проверку доступа и не содержит ключей авторизации.

Веб-сервис по внешней ссылке не получает контекст карточки автоматически. Доступность контекста зависит от поддерживающего его места запуска; отсутствующий метод хоста может вернуть ошибку. Подписка уведомляет о следующих изменениях, первоначальные данные читайте отдельно.

## Тема

```ts
const theme = synchra.getSynchraTheme(); // { active, current, themes } | null
const unsubscribe = synchra.onSynchraThemeChange((next) => {
  document.body.style.backgroundColor = next.current.primary;
  document.body.style.color = next.current.text;
});
unsubscribe();
```

`active` — `light` или `dark`, `current` — актуальные цвета текущей платформы, `themes` — базовые палитры. Общие ключи: `primary`, `secondary`, `text`, `title`, `elements`, `inputGrey`, `border`, `controlPrimary`, `error`, `success`, `button`, `buttonText`, `white`. Не фиксируйте мобильные цвета в веб-интерфейсе. Веб-клиент получает тему от проверенного родительского окна; до первого сообщения метод возвращает `null`. Чтение возвращает копию.

Для совместимости сохранены `await getThemeState()` и `onThemeAppearance(callback)`. Подписка на полную палитру предпочтительна для обновления оформления без перезагрузки.

## Контекст компании и Open API

`await getProviderContext()` возвращает контекст текущей компании без её токена авторизации. Набор полей зависит от платформы: в вебе доступен сокращённый контекст с `provider_id`, `profile_id` и `role.permissions`. `provider_id` может быть строкой или числом. Проверяйте необязательные для вашей платформы данные.

`requestApi<T>(payload)` сохраняет формат ответа `{ code?, result, message?, status? }`. Используйте только разрешённые публичные Open API операции из документации Synchra24. SDK не даёт доступа к служебным маршрутам приложения и не обходит права или подписку.

Payload: `method` (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), `path`; необязательные `body`, `query`, `apiVersion`, `form`. `form` — JSON-совместимый объект или массив `{ name, value }`; бинарные объекты через JSON-мост напрямую не передаются. Веб-хост не разрешает произвольные `requestApi()` автоматически; готовые методы переменных и артефактов используйте напрямую.

## Мобильные возможности

Все методы ниже возвращают Promise. В вебе вместо мобильного результата приходит `SynchraUnsupportedWebCall`; проверяйте `ignored`, как в примере QR выше. Отмена и необходимость разрешений обрабатываются принимающим приложением.

| Метод                                        | Параметры                                                          | Успешный мобильный результат                                                                          |
| -------------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| `getGeoPosition()`                           | —                                                                  | `latitude`, `longitude`, `altitude`, `accuracy`, `altitude_accuracy`, `heading`, `speed`, `timestamp` |
| `takePhoto(options?)`                        | `use_front_camera?`, `upload?` (по умолчанию `true`)               | `file`, `bucket`, `base64`, `name`, `type`                                                            |
| `pickPhoto(options?)`                        | `upload?`                                                          | Как у `takePhoto()`                                                                                   |
| `pickFile(options?)`                         | `upload?`                                                          | `file`, `bucket`, `local_uri`, `name`, `type`, `size`                                                 |
| `scanQr()`                                   | —                                                                  | `value`, необязательный `type`                                                                        |
| `selectUsers(options?)`                      | `users?: number[]`, `all_users?: boolean`                          | `{ users: number[] }`                                                                                 |
| `selectDate(options?)`                       | `date?: string` (`YYYY-MM-DD`)                                     | `{ date: string \| null }`                                                                            |
| `selectDateRange(options?)`                  | `start_date?`, `end_date?`                                         | `{ start_date, end_date }`                                                                            |
| `selectTime(options?)`                       | `time?: string` (`HH:mm`) или `hours?`, `minutes?`                 | `{ time, hours, minutes }`                                                                            |
| `getS3Image(options)` / `getS3File(options)` | `file`, `response_type?: 'local_uri' \| 'base64'`                  | `file`, `local_uri`, `base64`, `response_type`, `source_url`                                          |
| `navigate(options)`                          | `action?`, `screen?`, `params?`                                    | `{ success, action, screen }`                                                                         |
| `showSnackbar(options)`                      | `message`, `type?`, `timeout?`                                     | `{ shown: boolean }`                                                                                  |
| `openModal(options)`                         | `text`, `title?`, `primary_button_text?`, `secondary_button_text?` | `{ action: 'primary' \| 'secondary' \| 'dismiss' }`                                                   |

Без загрузки фото `file` и `bucket` равны `null`; файл выбора сохраняет `local_uri`. Для S3 bucket выбирается текущей компанией; передавать его не нужно. По умолчанию S3 возвращает локальную ссылку, `base64` запрашивается явно.

Навигация поддерживает `navigate`, `push`, `replace`, `go_back`, `pop_to_top`; имена экранов определяет приложение. Типы snackbar: `success`, `error`, `warn`, `empty`.

## Ошибки и жизненный цикл

```ts
import { SynchraBridgeError } from "@synchra24/app";

try {
  await synchra.setVariable("settings", { enabled: true }, { revision: 1 });
} catch (error) {
  if (error instanceof SynchraBridgeError && error.code === 409) {
    // Предложите обновить данные перед повторной записью.
  }
}

synchra.destroy();
```

Методы запросов отклоняют Promise при недоступном мосте, таймауте, ошибке проверки или отказе хоста. Ошибки хоста сохраняют числовой `code` и необязательный `status`. Синхронные getters переменных выбрасывают исключение непосредственно.

`destroy()` снимает подписки, очищает кеш и отклоняет ожидающие запросы. Отдельные клиенты не уничтожают обработчики друг друга. После уничтожения не отправляйте новые запросы; создайте новый экземпляр. При размонтировании внешнего приложения вызывайте `destroy()`, а для подписок готового встроенного `synchra` — только свои функции отписки.

## TypeScript

Декларации поставляются в пакете. Кроме прежних типов payload доступны `SynchraRuntime`, `SynchraNativeResult<T>`, `SynchraUnsupportedWebCall`, `SynchraServiceVariable<T>`, `SynchraArtifact<T>`, `SynchraWidgetContext<T>`, `SynchraWidgetPlacement`, `SynchraEventReceipt` и `SynchraBridgeError`.

При обновлении старого клиента учитывайте объединённые типы результатов нативных методов: прежде чем читать `photo.file` или `qr.value`, исключите вариант с `ignored: true`.

## Разработка и выпуск

```bash
npm ci
npm run typecheck
npm test
npm pack --dry-run
```

Сборка создаёт ESM и декларации в `dist`. В пакет включаются `dist`, README, package.json и лицензионный файл. Перед выпуском проверьте поддержку методов в целевых версиях веб-хоста, мобильного приложения и сервера. Публикация SDK не разворачивает эти компоненты.

Публикация подготовленной версии выполняется отдельно уполномоченным владельцем пакета: `npm publish --access public`.


## Внутренняя навигация сервиса

В мобильном приложении с поддержкой `serviceNavigation` используйте одну нативную кнопку «Назад» для вложенных экранов:

```ts
const unsubscribe = app.onBack(() => openPreviousScreen());
const result = await app.setNavigationState({ canGoBack: true, title: 'Настройки' });
// На главном экране сервиса:
await app.setNavigationState({ canGoBack: false, title: '' });
// При размонтировании:
unsubscribe();
```

`onBack` принимает `() => void | Promise<void>` и возвращает отписку. Активен один обработчик на экземпляр SDK. События другой сессии игнорируются; повторные события не запускают параллельные обработчики. `setNavigationState` возвращает `{ supported: boolean }`. Заголовок ограничен 120 символами; пустое значение восстанавливает имя сервиса. При `supported: false` оставляйте собственную кнопку возврата. API не меняет историю веб-браузера и не перехватывает навигацию карточки из встроенного виджета. Отписка, `destroy()`, перезагрузка и смена компании снимают внутренний перехват. Реализовано событиями моста `app.navigation.state` и `app.navigation.back`; токен и session_id передаются SDK автоматически.

### Native content sheets (1.2.0)

`openSheet(definition, {id?})` opens a version-1 declarative content sheet when the mobile
host advertises `nativeSheet:1`; otherwise it returns `{supported:false}`. Prefer
App UI `s24-sheet.show(definition)` for automatic web fallback. `closeSheet(id)` cancels
a matching sheet. The result is `{supported:true,cancelled:true}` or
`{supported:true,cancelled:false,action,values}`. The native host validates the content,
service token, chosen values and request/session correlation. Definitions support text,
sections, dividers, input/select/toggle fields and submit/reset/cancel actions. Reset
changes only the draft. HTML, scripts and arbitrary native component properties are not
accepted. Business validation and persistence remain in your service backend.
