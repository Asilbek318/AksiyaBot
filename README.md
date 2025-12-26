# BookTech Telegram Bot - Railway Deploy

## 🚀 Railway'ga Deploy Qilish

### 1. GitHub'ga yuklash
Bu papkadagi barcha fayllarni GitHub repositoriyasiga yuklang.

### 2. Railway'da yangi loyiha yaratish
1. [railway.app](https://railway.app) saytiga kiring
2. "New Project" → "Deploy from GitHub repo" tanlang
3. Repositoriyangizni tanlang

### 3. Environment Variables o'rnatish
Railway dashboard → Variables bo'limida quyidagilarni qo'shing:

```
TELEGRAM_TOKEN=your_bot_token_here
ADMIN_ID=your_telegram_id
ADMIN_PASSWORD=your_password
ADMIN_LINK=@your_channel
MAJBURIY_KANALLAR=@channel1,@channel2
```

### 4. Deploy
Railway avtomatik deploy qiladi.

## 📁 Fayllar

- `bot.py` - Asosiy bot kodi
- `requirements.txt` - Python kutubxonalari
- `nixpacks.toml` - Railway build sozlamalari
- `Procfile` - Start command

## ⚠️ Muhim

- `runtime.txt` OLIB TASHLANDI - Railway nixpacks.toml ishlatadi
- Excel fayllar Railway'da saqlanmaydi (restart bo'lsa yo'qoladi)
- Ma'lumotlar uchun PostgreSQL qo'shishni tavsiya qilamiz
# AksiyaBot
# AksiyaBot
# AksiyaBot
