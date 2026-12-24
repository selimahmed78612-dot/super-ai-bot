# Savage Bhai — Telegram Group AI Bot 💀

Hinglish me baat karne wala, meme-loving, dark-humor aur savage-roast wala Telegram group AI bot.
Engine: **Google Gemini** (REST API, koi extra SDK nahi).

## Features

- **Human-like Hinglish persona** — "Savage Bhai", group ka savage member, robotic assistant nahi
- **Dark memes & roasts** — `/roast`, `/meme`, `/dark` commands
- **Smart triggers** — bot ko `@username` karo, uske message ko reply karo, ya commands use karo
- **Chat memory** — har group ke last 10 turns yaad rehta hai (`/reset` se clear)
- **Group-only** — sirf configured group me kaam karta hai
- **Typing indicator** — reply se pehle "typing..." dikhata hai
- **Cooldown** — 7 sec per user, spam control
- **24/7 via GitHub Actions** — scheduled workflow har 6 ghante me bot ko restart karta hai

## Commands

| Command | Kaam |
|---|---|
| `/ai <sawal>` | Kuch bhi poochho (alias: `/savage`) |
| `/roast [naam]` | Kisi ko (ya khud ko) savage roast karo |
| `/meme [topic]` | Meme caption banao |
| `/dark [topic]` | Dark humor sunao |
| `/reset` | Chat history clear (group admin only) |
| `/id` | Chat ID, user ID, bot username |
| `/ping` | Bot zinda hai ya nahi |
| `/help` | Saare commands |

Ya phir group me: `@<bot_username> kuch bhi likho` ya bot ke message ko reply karo.

## Local Run

```bash
cp .env.example .env
# .env me apna TELEGRAM_BOT_TOKEN, GEMINI_API_KEY, ALLOWED_GROUP_ID bharo
pip install -r requirements.txt
python bot.py
```

## GitHub Actions Deploy

Repo me ye 3 secrets add karo (`Settings → Secrets and variables → Actions`):

| Secret | Value |
|---|---|
| `TELEGRAM_BOT_TOKEN` | BotFather ka bot token |
| `GEMINI_API_KEY` | Google Gemini API key |
| `ALLOWED_GROUP_ID` | `-1003150635517` |

Workflow `.github/workflows/bot.yml` automatically:
- Har 6 ghante me run hota hai (cron `0 */6 * * *`)
- Ek run ~5h55m chalta hai, phir gracefully stop hota hai
- `concurrency` ki wajah se do run overlap nahi hote
- Manually bhi start kar sakte ho: Actions → Savage Bhai Telegram Bot → Run workflow

> **Note:** Scheduled workflows ko GitHub 60 din repo inactivity ke baad disable kar sakta hai. Beech me ek commit kar dete rehna.

## Env Variables

| Variable | Description |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Telegram Bot token (required) |
| `GEMINI_API_KEY` | Gemini API key (required) |
| `GEMINI_MODEL` | Default `gemini-3.5-flash` |
| `ALLOWED_GROUP_ID` | Bot sirf is group ID me kaam kare (0 = kahi bhi) |
| `OWNER_USER_ID` | Optional owner user ID |
