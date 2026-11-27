# ITC Challenge 3.0 · прогрес

Сторінка прогресу учасників ITC Challenge 3.0 (1–28 грудня 2026).

- `index.html` — сама сторінка. Нічого не збирає, лише показує.
- `data.json` — дані, які вона читає при кожному відкритті. Зараз там демо-дані (`"demo": true`).

## Формат `data.json`

```json
{
  "demo": false,
  "start": "2026-12-01",
  "days": 28,
  "updated": "2026-12-10T18:00:00+02:00",
  "participants": [
    {
      "name": "Ім'я",
      "username": "telegram_username",
      "avatar": null,
      "min": 15,
      "max": 20,
      "posts": [{ "d": "2026-12-02", "type": "рілс" }]
    }
  ]
}
```

- `type`: `рілс`, `пост`, `сторіс` або `телеграм`. Один запис у `posts` — одна одиниця контенту (запис `сторіс` — це 5 сторіс).
- `avatar`: `null` або картинка як `data:image/jpeg;base64,...`.
- Файл двічі на день перезаписує сценарій у n8n.

## Як увімкнути сторінку

Settings → Pages → Source: Deploy from a branch → Branch: `main`, папка `/ (root)`.
