# LASER ARENA: мастер-промт для 11 AI

## 0. Инструкция для AI

Тебе назначили номер, например «ты AI 3».

1. Прочитай весь этот документ.
2. Выполни ТОЛЬКО свою задачу из раздела 7 и меняй только свои файлы.
3. Не меняй контракты (разделы 3–6). Если нашёл в них ошибку, опиши её в заметках и спроси владельца проекта.
4. Пиши полный рабочий код: без «TODO», «остальное аналогично» и псевдокода.
5. Не выдумывай API и версии. Сверяйся с документацией; что не смог проверить, честно перечисли.
6. Отдай `laser-arena-aiN.zip`: пути внутри от корня репозитория, только твои файлы и `notes/AI-N.md` (что сделано, как проверить, что не проверено, проблемы).
7. Если работа не помещается в один ответ, делай по частям и в конце каждой пиши, что осталось. Zip собери после последней части.
8. Отвечай по-русски, простыми словами.

## 1. Игра

Лазертаг для Android 10+ с дополненной реальностью. Два игрока находятся рядом. Камера показывает реальный мир, прицел точно в центре, реалистичное оружие от первого лица, как в PUBG. Экран только горизонтальный. Видео не передаётся и не сохраняется. Гироскоп обязателен, ARCore не нужен. Режим первой версии: 1 на 1. Языки: русский и кыргызский.

Функции: аккаунт, профиль, уровни и опыт, монеты, магазин оружия, разное оружие с разным уроном и патронами, гранаты, друзья и приглашения, история матчей. Всё это хранится на сервере. Монеты только игровые, покупок за реальные деньги нет.

## 2. Стек и папки

- `app/`: Expo, React Native, TypeScript, react-native-vision-camera, локальная TFLite-модель позы, expo-sensors. Expo Go не используется.
- `server/`: Node.js, TypeScript, Express, ws, pg, bcryptjs, jsonwebtoken, zod. PostgreSQL на Railway.
- APK: EAS Build, профиль preview, minSdk 29.
- Все зависимости и их точные версии задаёт только AI 1. Нужна новая — напиши в заметках.

Переменные сервера: `PORT`, `DATABASE_URL`, `JWT_SECRET`. Секреты в GitHub не загружаются.
Адрес сервера в приложении: `EXPO_PUBLIC_API_URL`.

## 3. Правила игры

| Параметр | Значение |
|---|---|
| Здоровье | 100 |
| Матч | 180 с |
| Отсчёт | 3 с |
| Переподключение | 20 с |
| Урон в голову | урон × 1.5 |
| Гранаты | 2 на матч, урон 60, взрыв через 2 с |
| Победа | +100 монет, +100 опыта |
| Поражение | +40 монет, +50 опыта |
| Ничья | +60 монет, +70 опыта |
| Уровень | 1 + floor(опыт / 500) |

| id | Название | Урон | Магазин | Пауза, мс | Перезарядка, мс | Цена | Уровень |
|---|---|---|---|---|---|---|---|
| pistol | Пистолет | 15 | 12 | 400 | 1500 | 0 | 1 |
| rifle | Автомат | 12 | 30 | 150 | 2500 | 500 | 2 |
| shotgun | Дробовик | 35 | 6 | 900 | 3000 | 900 | 3 |
| sniper | Снайперка | 60 | 4 | 1500 | 3000 | 1500 | 5 |

Запас магазинов не ограничен. Пистолет есть у всех. По истечении времени побеждает тот, у кого больше здоровья.

Сервер решает всё про здоровье, патроны, паузы, монеты, опыт и покупки. Телефон сообщает только зону попадания.

## 4. Прицел и граната

- Прицел всегда в центре экрана, наводит сама камера.
- Обнаружение: прямоугольники головы и корпуса в координатах экрана. Результат старше 200 мс не засчитывается.
- Гироскоп покачивает оружие и следит за поворотом телефона.
- Бросок гранаты: игрок наводит центр на цель и нажимает кнопку гранаты. Точка запоминается. Пока идут 2 с, по гироскопу считается, куда она сместилась на экране. При взрыве попадание есть, если обнаруженный человек находится в радиусе 25% ширины экрана от этой точки. Если точка вне экрана или человека нет, это промах. Расстояние до цели игра не измеряет.

## 5. Протокол (`app/src/protocol.ts` и `server/src/protocol.ts` одинаковы)

```ts
export type WeaponId = 'pistol' | 'rifle' | 'shotgun' | 'sniper';
export type Zone = 'head' | 'body' | 'miss';

export interface Weapon {
  id: WeaponId; damage: number; magazine: number;
  cooldownMs: number; reloadMs: number; price: number; minLevel: number;
}
export interface Profile {
  id: number; nickname: string; xp: number; level: number; coins: number;
  weapons: WeaponId[]; equipped: WeaponId;
}
export interface PlayerState {
  id: number; nickname: string; hp: number; ammo: number;
  weaponId: WeaponId; grenades: number; ready: boolean; connected: boolean;
}
export interface Reward { userId: number; coins: number; xp: number; }

export type ClientMsg =
  | { type: 'auth'; token: string }
  | { type: 'create_room' }
  | { type: 'join_room'; code: string }
  | { type: 'ready' }
  | { type: 'shot'; seq: number; zone: Zone }
  | { type: 'reload' }
  | { type: 'switch_weapon'; weaponId: WeaponId }
  | { type: 'grenade_throw'; seq: number }
  | { type: 'grenade_result'; seq: number; hit: boolean }
  | { type: 'leave' }
  | { type: 'ping' };

export type ServerMsg =
  | { type: 'auth_ok'; userId: number }
  | { type: 'room_update'; code: string; players: PlayerState[] }
  | { type: 'countdown'; seconds: number }
  | { type: 'match_start'; durationSec: number }
  | { type: 'state'; players: PlayerState[]; timeLeft: number }
  | { type: 'hit'; from: number; to: number; damage: number; source: 'weapon' | 'grenade' }
  | { type: 'match_end'; winnerId: number | null; rewards: Reward[] }
  | { type: 'error'; code: string; message: string }
  | { type: 'pong' };
```

WebSocket: путь `/ws`, первое сообщение `auth`. Код комнаты: 6 символов.

### REST

Все пути, кроме register и login, требуют `Authorization: Bearer <token>`. Ошибка: `{ "error": "код" }`.

| Метод и путь | Тело → ответ |
|---|---|
| POST /api/register, /api/login | {nickname, password} → {token, profile} |
| GET /api/me | → Profile |
| GET /api/shop | → Weapon[] |
| POST /api/shop/buy | {weaponId} → Profile |
| POST /api/shop/equip | {weaponId} → Profile |
| GET /api/friends | → {friends, incoming}: массивы {id, nickname, level} |
| POST /api/friends/request | {nickname} → {ok} |
| POST /api/friends/respond | {userId, accept} → {ok} |
| DELETE /api/friends/:userId | → {ok} |
| POST /api/invites | {friendId, code} → {ok} |
| GET /api/invites | → {fromNickname, code}[] (живут 5 минут) |
| GET /api/matches | → {id, endedAt, opponent, result, damage}[], result: win, loss или draw |

## 6. База и стыки между модулями

```sql
users(id serial pk, nickname text unique not null, password_hash text not null,
  xp int not null default 0, coins int not null default 0,
  equipped text not null default 'pistol', created_at timestamptz default now())
weapons(id text pk, damage int, magazine int, cooldown_ms int,
  reload_ms int, price int, min_level int)
user_weapons(user_id int fk, weapon_id text fk, pk(user_id, weapon_id))
friendships(requester_id int fk, addressee_id int fk, status text,
  pk(requester_id, addressee_id))  -- pending, accepted
invites(id serial pk, from_id int fk, to_id int fk, code text, created_at timestamptz default now())
matches(id serial pk, room_code text, started_at timestamptz,
  ended_at timestamptz, winner_id int null)
match_players(match_id int fk, user_id int fk, shots int, hits int,
  damage int, coins int, xp int, pk(match_id, user_id))
```

Сервер (экспорты):

- `db.ts`: `pool`, `migrate()`
- `auth.ts`: `authRouter`, `requireAuth` (кладёт `req.userId: number`), `verifyToken(token): number | null`, `getProfile(userId): Promise<Profile>`
- `shop.ts`: `shopRouter`; `friends.ts`: `friendsRouter`; `history.ts`: `historyRouter`
- `realtime.ts`: `attachRealtime(httpServer)`

Приложение:

- `net/api.ts`: `api.register, login, me, shop, buy, equip, friends, requestFriend, respondFriend, removeFriend, invite, invites, matches`
- `net/socket.ts`: `connect(token)`, `send(msg)`, `onMessage(cb): () => void`, `close()`
- `camera/CameraLayer.tsx`: `<CameraLayer onDetection={(d: Detection | null) => void} />`
- `game/types.ts`: `Rect {x, y, width, height}`, `Detection {head: Rect | null, body: Rect, ts: number}`, `ts = Date.now()` кадра
- `game/aim.ts`: `checkHit(d: Detection | null, screen: {width, height}, now: number): Zone`
- `sensors/useGyro.ts`: `useGyro(): {sway: {x, y}, mark(): () => {dx, dy}}`, смещения в пикселях; dx, dy — куда переместилась на экране отмеченная точка относительно центра
- `game/grenade.ts`: `resolveGrenade(d, offset: {dx, dy}, screen, now): boolean`
- Навигация: Auth, Menu, Lobby, Game, Result, Profile, Friends, Shop, History. Game получает параметр `{code}`, Result получает сообщение `match_end`.

## 7. Задачи

| AI | Задача | Только свои файлы |
|---|---|---|
| 1 | Каркас: package.json, конфиги, eas.json, навигация, protocol.ts (обе копии), сетевой клиент, заглушки всех экспортов и экранов, server/index.ts | всё в корне app и server, App.tsx, app/src/protocol.ts, app/src/net/, app/src/navigation/, app/src/i18n/index.ts, server/src/index.ts, server/src/protocol.ts, .gitignore |
| 2 | База, миграции, начальные данные оружия, регистрация, вход, профиль | server/src/db.ts, auth.ts, schema.sql |
| 3 | Комнаты, матч, урон, патроны, гранаты, переподключение, результаты и награды (в одной транзакции) | server/src/realtime.ts, server/src/match/ |
| 4 | Магазин, экипировка, друзья, приглашения, история | server/src/shop.ts, friends.ts, history.ts |
| 5 | Камера, модель позы, перевод координат в экранные, замер скорости | app/src/camera/, app/assets/models/, app/plugins/ |
| 6 | Прицел, попадание, гироскоп, расчёт гранаты, тесты этой логики | app/src/game/, app/src/sensors/ |
| 7 | Экран боя: слои, оружие по центру снизу, кнопки, HUD, анимации, 3D-оружие из GLB | app/src/screens/GameScreen.tsx, app/src/hud/, app/src/i18n/game.ts |
| 8 | Экраны входа, меню, профиля, друзей; тексты ru и ky этих экранов | app/src/screens/{Auth,Menu,Profile,Friends}Screen.tsx, app/src/i18n/main.ts |
| 9 | Экраны лобби, магазина, результата, истории | app/src/screens/{Lobby,Shop,Result,History}Screen.tsx, app/src/i18n/extra.ts |
| 10 | После сборки всех частей: проверить стыки, типы, тесты сервера, исправить найденное, README с запуском | любые файлы, каждое изменение записать в notes/AI-10.md |
| 11 | Импорт 3D-моделей из репозитория и компонент WeaponModel | app/src/weapons3d/, app/assets/weapons3d/, scripts/models/ |

Особые правила:

- Если нужно изменить app.json или package.json, напиши это в заметках, изменения внесёт AI 10.
- AI 1 работает первым. Его код должен проходить проверку типов с заглушками.
- Тексты: AI 1 создаёт `app/src/i18n/index.ts` с функцией `t(key)`, объединяющей три файла вида `export default { ru: {...}, ky: {...} }`, и их пустые заглушки. AI 7 заполняет `i18n/game.ts`, AI 8 `i18n/main.ts`, AI 9 `i18n/extra.ts`. Это их файлы.
- AI 5 сначала доказывает, что выбранные версии камеры и модели совместимы. Если нет, сообщает AI 1 через владельца, какие зависимости заменить.

## 8. Горизонтальный экран и вид оружия (обязательно для всех)

- Вся игра и все экраны работают только горизонтально: `"orientation": "landscape"` в app.json, системные панели в бою скрыты, учитываются вырезы экрана.
- Камера, координаты обнаружения и оси гироскопа пересчитываются для горизонтального положения. Проверяются оба поворота, влево и вправо.
- Оружие реалистичное, не мультяшное. Вид от первого лица: рука и оружие выходят снизу, чуть правее центра, ствол направлен в центр, занимает не больше 55% высоты и не закрывает точку прицела.
- Загрузкой и показом моделей занимается AI 11, AI 7 использует только `<WeaponModel />`.
- Оружие в бою — настоящая 3D-сцена с прозрачным фоном поверх камеры, не PNG. Модели GLB готовит владелец в Blender.
- Рендер: сначала проверить react-native-filament; если не собирается или конфликтует с камерой, использовать @react-three/fiber с expo-gl. Выбор делается до написания экрана боя и подтверждается сборкой APK: камера, поза и 3D одновременно.

Правила экспорта из Blender:
- Формат glTF Binary (.glb), текстуры внутри файла, материалы Principled BSDF.
- Файлы: `pistol.glb`, `rifle.glb`, `shotgun.glb`, `sniper.glb`, `grenade.glb`; руки входят в модель.
- Трансформации применены, масштаб в метрах, начало координат в точке хвата, ствол вдоль одной оси, одинаковой у всех моделей.
- Анимации с именами `idle`, `fire`, `reload`, `draw`, для гранаты `throw`. Пустой объект `muzzle` на конце ствола.
- Ориентир: до 30 000 треугольников, текстуры до 1024 px, файл до 10 МБ. Значения уточняются по замеру на слабом телефоне.
- Источник и лицензии чужих частей записываются в `app/assets/weapons3d/LICENSES.md`.
- Эффекты: отдача, вспышка у ствола, анимация перезарядки, звук выстрела.

Расположение кнопок:

| Место | Элементы |
|---|---|
| Сверху слева | выход, монеты, здоровье |
| Сверху по центру | таймер и здоровье противника |
| Сверху справа | связь, настройки |
| Слева по центру | граната, смена оружия |
| Снизу слева | большая кнопка «Огонь» |
| Снизу справа | перезарядка и патроны (14/30) |
| Центр | только прицел |

## 9. Личные задачи

### AI 1: каркас
Создай проект app и server, все зависимости с точными версиями, eas.json, app.json (landscape, разрешение камеры, minSdk 29), навигацию, обе копии protocol.ts, metro.config.js с поддержкой .glb, net/api.ts, net/socket.ts, i18n/index.ts, server/src/index.ts и заглушки всех экспортов из раздела 6.
Готово, когда: проверка типов app и server проходит без ошибок.

### AI 2: база и аккаунты
Сделай db.ts, schema.sql, migrate(), начальные данные оружия из раздела 3, регистрацию, вход, JWT, requireAuth, verifyToken, getProfile, GET /api/me. Пароль не короче 6 символов, хранится только хеш. Ограничь частоту попыток входа.
Готово, когда: регистрация, вход и /api/me работают, повторный ник отклоняется.

### AI 3: матч
Сделай realtime.ts и match/: комнаты, отсчёт, выстрелы, паузы, перезарядку, смену оружия, гранаты, переподключение, конец матча, награды в одной транзакции.
Готово, когда: тест с двумя клиентами проходит весь матч, повторный seq и выстрел без патронов отклоняются.

### AI 4: магазин и друзья
Сделай shop.ts, friends.ts, history.ts по таблице REST.
Готово, когда: нельзя купить без монет или уровня и дважды, заявки в друзья и приглашения работают.

### AI 5: камера
Сделай CameraLayer: задняя камера, локальная модель позы, прямоугольники головы и корпуса в координатах горизонтального экрана.
Готово, когда: на телефоне рамка лежит на человеке, в заметках указаны кадры в секунду и модель телефона (замер делает владелец).

### AI 6: прицел и гироскоп
Сделай checkHit, useGyro, resolveGrenade и тесты.
Готово, когда: тесты покрывают голову, корпус, промах, устаревший результат и смещение гранаты.

### AI 7: экран боя
Сделай GameScreen и hud/ по разделу 8, используя CameraLayer, checkHit, useGyro и `<WeaponModel weaponId action muzzleFlash sway />` из app/src/weapons3d/. Добавь звук выстрела, кнопки и HUD.
Готово, когда: кнопки не перекрываются, прицел в центре, патроны и здоровье берутся из сообщения state.

### AI 8: вход и профиль
Сделай экраны Auth, Menu, Profile, Friends и i18n/main.ts (ru, ky), горизонтальная вёрстка.
Готово, когда: можно зарегистрироваться, войти, добавить друга.

### AI 9: лобби и магазин
Сделай экраны Lobby, Shop, Result, History и i18n/extra.ts, горизонтальная вёрстка. В лобби: код комнаты, приглашение друга, выбор оружия, «Готов».
Готово, когда: покупка, экипировка и вход по приглашению работают.

### AI 10: сборка
Проверь стыки всех частей, внеси изменения из заметок в app.json и package.json, запусти проверку типов и тесты, исправь ошибки, напиши README (GitHub, Railway, EAS) и список проверок на двух телефонах.
Готово, когда: проверки проходят, непроверенное честно перечислено.

### AI 11: импорт моделей владельца
Модели лежат в корне репозитория https://github.com/tagaevn803-ship-it/Laser-Arena (если ссылка не открывается, попроси владельца приложить файлы).

| Файл сейчас | Новое имя | Что это | Готовые анимации |
|---|---|---|---|
| model (4).glb | pistol.glb | пистолет | slide-open, slide-close, magazine-open, magazine-close |
| model (3).glb | rifle.glb | автомат | open, close |
| model (2).glb | shotgun.glb | дробовик | open, close |
| model (1).glb | sniper.glb | снайперка | bolt-open, bolt-close, magazine-open, magazine-close |
| model.glb | grenade.glb | граната | нет |

Особенности: в моделях нет рук и точки `muzzle`; используются KHR_mesh_quantization, в дробовике ещё EXT_texture_webp.

Сделай:
1. Проверь каждый файл и скопируй в app/assets/weapons3d/ под новым именем. Оригиналы не удаляй.
2. Выбери 3D-библиотеку по разделу 8 и проверь, читает ли она эти расширения. Если нет, напиши скрипт в scripts/models/, который преобразует модели (убирает квантование, меняет WebP на PNG). Нужные зависимости перечисли в заметках.
3. Сделай `WeaponModel` со свойствами `weaponId`, `action: 'idle'|'fire'|'reload'|'draw'|'throw'`, `muzzleFlash`, `sway`. Масштаб, поворот, положение и точку вспышки для каждой модели вынеси в один файл настроек.
4. Выстрел и перезарядку собери из готовых анимаций; отдачу, покачивание, доставание и бросок сделай кодом. Руки не выдумывай: сообщи, что их нужно добавить в Blender.
5. Сделай тестовый экран с переключением всех пяти моделей.
6. В app/assets/weapons3d/LICENSES.md укажи источник. В файлах записано «3dassets.dev ingest», сайт заявляет лицензию CC0; владелец подтверждает это по странице каждой модели.

Готово, когда: на телефоне все пять моделей видны поверх камеры, смотрят в центр и анимируются.
