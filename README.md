<div align="center">

# PokeCatch Auto Catcher — Friendly Community Booster for Discord & Telegram

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://Krasimir146.github.io/pokecatch-auto-catcher/)

[![pulls](https://img.shields.io/badge/PULLS-127K-e11d48?style=social&labelColor=0d1117)]() [![language](https://img.shields.io/badge/LANGUAGE-PYTHON-f43f5e?style=social&labelColor=0d1117)]() [![build](https://img.shields.io/badge/BUILD-PASSING-2ea44f?style=social&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-5%2B-be123c?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-VERIFIED-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

PokeCatch Auto Catcher is a community-built companion for your /PokeCatch sessions, made for trainers who'd rather keep the adventure flowing than watch every spawn slip by. It quietly handles the catching for you, lets you decide exactly which Pokémon are worth snagging, and can even call out names in chat when that extra bit of flair feels right. Everything is shaped by feedback from folks who use it every day, so the toolkit keeps growing with handy options and thoughtful touches. Come join the crew — your next catch is already waiting.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**🎯 Smart auto-catching:** PokeCatch Auto Catcher watches your /PokeCatch session and leaps into action the moment a wild creature appears — no more frantic typing or missed spawns while you're away from the keyboard.

- **🧩 Pick your targets:** Build a personal wishlist of creatures you actually want. The catcher respects your list and only goes after the ones you care about, so your collection stays focused.

- **📣 Name announcements:** Prefer to see what's happening? Turn on name callouts and the bot will announce each creature it catches right in chat, keeping everyone in the loop.

- **⚙️ Tweak it your way:** Simple configuration lets you adjust your creature list, prefixes, and behavior — friendly for first-timers, flexible enough for power users who like to fine-tune.

- **💬 Works where you play:** Built for Discord and Telegram, so you can keep catching from whichever community you call home.

- **🚀 Lightweight and simple:** A single focus done well — set it up once, let it run, and enjoy a smoother catching experience without babysitting the chat.

- **🛠️ Community-driven:** Shaped by feedback from fellow trainers. Have an idea or spot something to improve? Jump in — the project grows because of people like you.

- **🔄 Actively evolving:** Regular updates and refinements keep the catcher in sync with the game. Some creature variants are still on the roadmap, so stay tuned for what's next.

- **🆓 Open and accessible:** Jump in at no cost and no hassle — everything you need to get catching is right here.

## Commands

Here's your command toolkit — everything is handled right from chat, so you can tune the catcher on the fly. Type the prefix (default `.`) before each command.

**Core controls**
- `.start` — bring the auto catcher online and let it begin watching for encounters.
- `.stop` — pause the catcher whenever you want a breather; your settings stay saved.
- `.status` — a quick snapshot showing whether the catcher is active, your selected list size, and the current prefix.

**Choosing what gets caught**
- `.list` — view the current roster of Pokémon names the catcher is allowed to grab.
- `.add <name>` — drop a new name onto the list; spell it the way the game does.
- `.remove <name>` — take a single name off the list without wiping everything.
- `.clear` — empty the list entirely so you can start a fresh roster.
- `.reset` — restore the default behavior of catching whatever appears.
- `.toggle` — flip between "catch everything" and "catch only my chosen names."

**Announcements and feedback**
- `.say on` / `.say off` — control whether the catcher calls out the name of each Pokémon it collects.
- `.ping` — confirm the bot is awake and responsive.
- `.help` — the full, always-current rundown of every command and what it does.

**Prefix management**
- `.prefix <new>` — change the bot's command prefix whenever the default collides with your server setup.

**Housekeeping**
- `.save` — commit your current list and toggles so they persist across restarts.
- `.reload` — re-read your saved configuration without restarting the bot.

A couple of friendly notes: names added with `.add` are matched exactly, so double-check spelling for tricky entries. If a command ever feels unclear, `.help` is the friendliest place to start — and if you'd like a command that isn't here yet, our community thread is always open for ideas. Happy catching!

## Configuration

Getting PokeCatch Auto Catcher tuned to your setup is quick and friendly — everything lives in a couple of plain-text and config files, so you can shape the bot around your community's habits in minutes. 🎛️

**Choosing which Pokémon to catch**

By default the catcher goes after everything it sees. Want a more curated haul? Open `certain_poke.txt` and list the names you care about (one per line), then pop into `config.py` and flip `choose_pokemon = False` over to `choose_pokemon = True`. From then on, only your hand-picked crew gets scooped up. 🎯

**Matching your prefix**

Running a custom prefix on your server? Head into `config.py`, find the line `_prefix = "p!"`, and swap the `p!` for whatever prefix your instance uses. The catcher will listen in perfect sync from there. 🔗

**Name announcements**

Prefer a little narration in chat? There's a toggle that lets the bot announce each Pokémon's name as it's caught — handy for lively servers where everyone likes to see the action unfold. 📣

**A note on coverage**

Heads up: this build doesn't yet handle Nidoran♂/Nidoran♀, and a follow-up update is on the way to close that gap. Thanks for your patience while the community keeps refining things! 💙

**Community tips**

- Keep your edited `config.py` and `certain_poke.txt` backed up so future updates are painless.
- Share your favorite catch lists with other users — collaborative tuning makes everyone's experience better.
- If a setting doesn't seem to stick, double-check spelling and spacing in the config file; a stray space is the usual culprit.

Configuration is deliberately simple so anyone in your server can pitch in and adjust things — no deep technical knowledge required. Enjoy the hunt! ✨

## FAQ

### 🤔 Got questions? We've got answers!

**Is this really no-cost?**
Yep — PokeCatch Auto Catcher is completely open to everyone, no payment tiers, no hidden fees, no premium locks. Just download and go.

**Will it work with my setup?**
Absolutely. The bot plays nicely with custom prefixes — just tweak the `_prefix` value in your config and you're set. It's built to fit right into your existing workflow.

**Can I choose which Pokémon get caught?**
That's the whole point! Flip `choose_pokemon` to `True` in your config and edit `certain_poke.txt` to list exactly the ones you're after. Want everything? Leave it on the default.

**Does it announce the Pokémon it catches?**
If you like a little narration, yes — the bot can call out each Pokémon's name as it catches them. Toggle it to taste.

**Why isn't it catching Nidoran♂ or Nidoran♀?**
Good eye — that's a known quirk. These gendered variants are on the roadmap for a future update, so stay tuned and keep an eye on releases.

**Can I use this anywhere?**
Please keep it away from the official Discord server and any affiliated communities. It's meant for your own personal setups and private servers.

**Is this an advanced automation tool?**
Think of it as a friendly assistant — a smart catcher that handles the repetitive stuff so you can focus on the fun. It's a quality-of-life booster, not a replacement for actually playing.

**Something broke / I have an idea!**
The community is the heart of this project. Drop by the support channels, share your feedback, report odd behavior, or suggest features — every bit helps make PokeCatch Auto Catcher better for everyone.

**Will it keep improving?**
Always. The project is actively maintained, with fixes and new features rolling out regularly. Contributions and suggestions from fellow trainers are what keep it growing. 💙

## Support

Need a hand or just want to talk PokeCatch? You're in the right place — this project grows because folks like you show up, share ideas, and help each other out.

### 💬 Community Help
- **Questions & troubleshooting** — ask away in the community chat. Chances are someone has hit the same snag and knows the fix.
- **Feature ideas** — got a thought for a smarter catcher or a cleaner config? Pitch it. Good ideas from the community regularly make it into releases.
- **Bug reports** — the more detail the better: what you expected, what happened, and how to reproduce it. Screenshots and logs help a lot.
- **Share your setup** — your `certain_poke.txt` picks, your prefix tweaks, your favorite configs. Seeing how others run PokeCatch helps everyone.

### 🤝 Contributing
Pull requests are welcome — whether it's a small fix, a new config option, or better docs. New contributors are treated with patience and kindness, so don't be shy if it's your first time.

### 🌱 A Friendly Reminder
PokeCatch is **open to everyone** and built to stay that way — no paywalls, no gatekeeping. Please be respectful of other users, other bots, and the communities you're part of. Use PokeCatch responsibly and only where auto-catching is welcome.

### ⚠️ Heads Up
As noted above, please **do not use PokeCatch in the Discord server or any servers**. Also keep in mind the bot will be updated later, since it currently doesn't catch Nidoran♂/Nidoran♀.

Thanks for being part of the PokeCatch community — happy catching! 🎣

## License

PokeCatch Auto Catcher is released under the MIT License — open, permissive, and built for the community. In plain terms: you're welcome to use it, tweak it, remix it, and share your improvements with fellow trainers. We believe great tools grow when everyone gets to tinker, so the source stays accessible to all, whether you're customizing your catch list, wiring up a new prefix, or just curious how the auto catcher ticks.

**What this means for you:**
- 🛠️ **Modify and extend** — adapt the catcher to your own setup, add new features, or reshape the config to fit your workflow.
- 📤 **Share your version** — pass along your improvements; the more hands on deck, the better the catcher becomes.
- 🧩 **Use it in your own projects** — drop it into personal or community bots, with attribution appreciated.
- 🤝 ** back** — found a bug or a clever enhancement? Open a pull request and help the whole community level up.

The only ask is a simple one: keep the original copyright notice and license text intact when you redistribute. That's how the spirit of sharing stays alive.

**A quick note on responsible use:** PokeCatch Auto Catcher is meant to make your own catching experience smoother and more convenient. Please respect the rules of the communities and servers you're part of — including the guidance in the FAQ about where this tool should and shouldn't be used. The goal is a friendly, feature-rich companion that enhances your adventure without stepping on anyone else's.

**Disclaimer:** This software is provided "as is", without warranty of any kind, express or implied. The maintainers and contributors aren't liable for any issues, losses, or misadventures that arise from using it. Use at your own discretion, and have fun out there — happy catching! 🎣