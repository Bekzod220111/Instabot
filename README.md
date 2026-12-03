# 🎬 Movie Code Bot

Telegram bot: foydalanuvchi kanalda ko'rgan **film raqamini** yuboradi, bot esa shu raqamdagi filmni darhol jo'natadi.

Python, [aiogram 3](https://docs.aiogram.dev/) va SQLite (aiosqlite) asosida yozilgan.

## ✨ Imkoniyatlar

- 🔢 **Raqam bo'yicha film** — foydalanuvchi `24` deb yozadi, bot filmni yuboradi
- 📡 **Kanaldan avtomatik qo'shish** — kanalga video joylasangiz va izohga (caption) raqam yozsangiz, bot o'zi bazaga qo'shadi (`24`, `#24`, `Kino 24 - Titanik` hammasi ishlaydi)
- 🛠 **Admin buyruqlari** — film qo'shish/o'chirish, ro'yxat, statistika
- 📢 **Broadcast** — barcha foydalanuvchilarga xabar yuborish va **48 soat ichida bekor qilish** (`/undo`)
- 🔎 **Qidiruv tarixi** — kim qaysi raqamni qidirgani va qachon
- 🚫 **Bloklaganlar ro'yxati** — botni kim bloklagani saqlanadi
- 🕒 Vaqtlar **Toshkent vaqtida** (UTC+5) saqlanadi

> Videoning o'zi serverda saqlanmaydi — bazada faqat Telegram `file_id` (matn) turadi, shuning uchun disk deyarli to'lmaydi.

## 📁 Loyiha tuzilishi

```
movie-bot/
├── bot.py            # kirish nuqtasi
├── config.py         # .env ni o'qiydi
├── database.py       # aiosqlite so'rovlari
├── states.py         # /add va /broadcast uchun FSM holatlari
├── handlers/
│   ├── admin.py      # admin buyruqlari
│   ├── channel.py    # kanaldan avtomatik qo'shish
│   └── user.py       # /start va raqam bo'yicha qidiruv
├── requirements.txt
└── .env.example
```

## 🚀 O'rnatish

1. [@BotFather](https://t.me/BotFather) orqali bot yarating va tokenni oling.
2. O'zingizning Telegram ID'ingizni [@userinfobot](https://t.me/userinfobot) dan bilib oling.
3. Kutubxonalarni o'rnating:
   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
4. `.env` fayl yarating (`.env.example` dan nusxa oling):
   ```env
   BOT_TOKEN=123456:ABC-sizning-tokeningiz
   ADMIN_IDS=123456789
   DB_PATH=movies.db
   CHANNEL_ID=-1001234567890
   ```
5. Ishga tushiring:
   ```bash
   python bot.py
   ```

### Kanaldan avtomatik qo'shishni yoqish

1. Botni kanalingizga **admin** qilib qo'shing.
2. Kanal ID'sini oling (kanaldan biror xabarni [@getidsbot](https://t.me/getidsbot) ga forward qiling) va `.env` dagi `CHANNEL_ID` ga yozing.
3. Kanalga video joylang, izohda raqam bo'lsin — bot o'zi saqlaydi.

## 🤖 Buyruqlar

**Foydalanuvchi**

| Buyruq | Vazifasi |
|---|---|
| `/start` | Botni ishga tushirish |
| `24` (istalgan raqam) | Shu raqamdagi filmni olish |

**Admin** (faqat `ADMIN_IDS` dagilar uchun)

| Buyruq | Vazifasi |
|---|---|
| `/add` | Film qo'shish (raqam → video) |
| `/delete <raqam>` | Filmni o'chirish |
| `/list` | Barcha filmlar ro'yxati |
| `/count` | Filmlar soni |
| `/stats` | Faol / bloklangan foydalanuvchilar va filmlar soni |
| `/blocked` | Botni bloklaganlar ro'yxati |
| `/recent` | Oxirgi 30 ta qidiruv |
| `/history <user_id>` | Bitta foydalanuvchining qidiruv tarixi |
| `/broadcast` | Hammaga xabar yuborish |
| `/undo <broadcast_id>` | Broadcast'ni o'chirish (48 soat ichida) |
| `/cancel` | Jarayonni bekor qilish |

## ☁️ Serverda 24/7 ishlatish (Ubuntu + systemd)

Bot long polling ishlatadi, shuning uchun doimiy ishlab turadigan jarayon kerak.

`/etc/systemd/system/moviebot.service`:

```ini
[Unit]
Description=Movie Telegram Bot
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/movie-bot
ExecStart=/home/ubuntu/movie-bot/venv/bin/python bot.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable moviebot
sudo systemctl start moviebot
journalctl -u moviebot -f     # loglar
```

Kodni yangilash:

```bash
git pull
sudo systemctl restart moviebot
```

## ⚠️ Muhim

- `.env` va `movies.db` fayllarini **GitHub'ga yuklamang** — `.gitignore` ga qo'shing (ichida token va foydalanuvchilar ma'lumoti bor).
- Serverda `movies.db` ni o'chirmang va ustiga yozmang — barcha filmlar va tarix shu yerda.
