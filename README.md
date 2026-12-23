<p align="center">
  <img src="logo-512.png" width="128" alt="NeoRiders Nackl Digger logo">
</p>

<h1 align="center">NeoRiders Nackl Digger</h1>

<p align="center">
  <b>All-in-one</b> Android app for Acki Nacki: <b>mining NACKL</b>, <b>Popit Game boost claims</b> and <b>MamaBoard upgrades</b> – 2 to 12 wallets at once on one phone or tablet.<br>
  The app taps for you, claims your rewards and boost – <b>100 % local, no cloud</b>.
</p>

<p align="center">
  <a href="https://github.com/NeoRider12/Nackl-Digger/releases/latest"><b>⬇ Download the latest APK</b></a>
  &nbsp;·&nbsp; Android 7+ &nbsp;·&nbsp; free &nbsp;·&nbsp; <a href="https://t.me/nackldigger">💬 Telegram group</a>
</p>

<p align="center">
  <img src="docs/screenshots/NacklDigger-Android-landscape.png" width="860" alt="Tablet in landscape with six wallets, five digging with Fast taps and one in standby; header with CPU, GPU, temperature, Pace and Ep; coloured wallet strength behind today's taps; tempo arrows behind the tap time">
</p>
<p align="center"><em>Tablet with six wallets: five digging with Fast taps on the GPU, one in standby · header: CPU 11 %, GPU 24 %, temperature, Pace and <b>Ep 64%</b> = credited epochs of the last hour · behind today's taps the <b>wallet strength</b> (100 % fresh → 13 % near the daily limit, green → red) · behind the tap time a tempo sign (↑ faster, ↓ slower, stop sign = holding after a jam) · session dots per wallet (green confirmed, red lost) · wallet level (Lv.) in every tap row · today's NACKL next to each name (demo values)</em></p>

> 🖥️ **100 % local – no cloud.** Everything runs on your own phone or tablet: mining, boost claims and MamaBoard upgrades. There is no server or cloud service in between, so nobody else holds your keys or logins – but it uses the **real computing power of your device**: it gets slower for other apps, uses battery and **can get very warm**. Keep it on the charger, out of the sun and without a case, and use the built-in heat protection.

> ⏳ **The current mining is coming to an end.** Acki Nacki has announced that the old mining closes around the end of December 2026 and that new **TEE Miners** take its place. Nackl Digger mines until then; after the switch it can no longer mine, and the TEE Miners are a different system that this app does not support. The latest release is planned as the last one. Your NACKL and your wallet key are in the AN Wallet, not in this app. For the rules of the new mining and what happens to the MamaBoard, please follow the official Acki Nacki channels. **Thank you to everyone who tested and sent logs!**

---

## Top features

- 🐝 **2, 4, 6, 8, 10 or 12 wallets on one device** – one tap row per wallet
- 🚀 **GPU assist** – the graphics chip searches the taps, 20× to 85× faster than one CPU core: ~10 % CPU, a cooler device and far more wallets per device (Tab S7 FE: 8 wallets at hard 21). WebGPU or OpenGL ES – also on Samsung Xclipse and older phones
- 🤖 **The app taps for you** – every wallet taps by itself, evenly spread, every tap visible in the row
- ⏱ **Fast taps** (default) – the GPU taps as fast as it safely can (70 taps in roughly 15–40 s) and slows down by itself when the device gets busy; *Classic* (one tap every 1.7 s, about 2 minutes per session) can be chosen in ⚙ → *Tap speed*. A short **GPU check** at the first start (a few seconds, progress bar) switches Fast on once if the GPU passes. Same payout per session as Classic (measured 3 Dec 2026), but a fresh session is ready in seconds – which is what lets *Premine: Auto* skip premining in a bad network. ⚙ → *Tap speed* shows a scale: now, the 15-minute mean and this device's fastest tap
- 💸 **Hardly any lost payouts** – a confirmed epoch is only paid out for about half an hour. If no further session of that wallet gets through in time, the app claims it itself and repeats that until the chain shows that it worked. Measured 21/22 Dec 2026 on two tablets in a weak network: about 10 % of the confirmed sessions unpaid before, about 1 % now
- 🛡 **Watcher** (optional) – if Android ends the app without warning, it is started again within ~4–10 minutes and the wallets that were ON continue
- 📊 **One clear number: Ep** – the header shows the **credited epochs of the last hour** (confirmed and skipped epochs counted – what really pays), green from 60 %, red below 40 %; tap it for the sessions of the last 15 min, last hour and today
- 💪 **Wallet strength** – a coloured percentage behind today's taps: what a session pays now compared with a fresh wallet (100 % up to ~3.5k taps, 0 % at 12k)
- ⏸ **Pause when the network refuses sessions** – if the contract keeps rejecting new sessions, the wallets pause (30 s up to 5 min) instead of tapping on and on; one wallet keeps trying every 45 s and all continue as soon as one gets through
- 🛟 **Premine: Auto** – premines the next session while the network is fine and switches that off when less than half of the last hour's sessions get through (back on from 65 %); ⚙ → *Premine* shows it on a scale with the 24-h range. A small red **⚡ emergency-light** sign on every running wallet shows when it is off. Measured: about 9 points more credited epochs without premining at ~50 % confirmed, 4–7 points better with it in a good network
- ⏻ **A real power button per wallet** – a softly breathing red standby light when off, a shimmer in the wallet's colour when on
- 👀 **Always see what's running** – *root 1/2 · submitting*, *proof 2/2 · submitting*, *premined · ready*, also for the previous session while the next one is already being mined
- 🧭 **Performance test** (speedometer button in ⚙ Settings) – measures CPU and GPU and tells you how many wallets your device can run
- 🔄 **Smart swap** – mark reserve wallets with an **S** (long press on the power button): when a running wallet is worn out late in the day, a fresh S-wallet takes over by itself – and at the new 24-h day everything switches back
- 🕐 **Own run times per wallet** – up to 3 on/off windows per 24-h epoch (e.g. 1–7 h and 15 h–end), shown as real clock times; the wallet switches on and off by itself, *Copy times* takes over the windows of another wallet; a small clock on the power button marks such wallets
- 📈 **Statistics chart** – credited epochs % per hour for today, yesterday, the day before and the 7-day mean, a mark where each 24-h epoch ended, and a crosshair to read any hour
- 🌱 **Boost auto-claim** – connect a wallet once and the app claims the Popit Game farm boost 5× a day and upgrades your MamaBoard when you have enough boost – up to level 72, never the levels above, where a try can fail and drop the board
- ↔️ **Swap places** – hold a wallet's name for 1.5 s and drag it onto another; *Wallet 1, 2, …* stay with the position, colours move with the wallet
- 🌙 **Smart swap (S-wallets)**
- **Why:** the NACKL per session falls with the taps a wallet already has that day – on average (23 Nov – 2 Dec, hour of the day taken out) full value up to ~3,000 taps, about 80 % at 6k, 40 % at 8.5k, a fifth at 10.5k, an eighth at 11.5k, and nothing after 12 000 (Miner contract); the curve shifts from day to day with how many and how fresh the other miners are. A fresh wallet earns full value even late in the day
- **Mark reserve wallets:** long press (0.6 s) on a wallet's power button → a small pulsing **S**. Long press again removes it. S-wallets stay off until they are needed
- **The rule:** a running wallet **above its *Earliest swap* value** (default 6,000 taps today; wallet sheet: 4k · 5k · 6k · 8k · 10k · **12k** – with 12k it runs to the daily limit, e.g. for the top ten) whose **last 6 payouts** are **15 % below** what the best free S-wallet would earn now (fresh value, minus its own taps today) is switched off – right after crossing the threshold, until 6 such payouts exist, its value is estimated from its fresh value and the measured curve, so the swap doesn't wait 40–80 min, the S-wallet on (*Smart swap: … → …* in the log). At most one swap per 20 min, a swapped-in wallet runs at least 1 h; when an S-wallet is worn out itself, the next one takes over
- **Daily limit reached:** when a wallet stops at 12,000 taps, the best free S-wallet takes over for the rest of the day
- **New 24-h day:** swapped-in S-wallets go off, the original wallets come back on
- **Knows your wallets:** the expected value per session is learned from each wallet's own payouts while it has fewer than 4,000 taps that day; until then it is estimated from the **wallet level**, read from the chain (S-wallets that are off are checked every 30 min). The wallet sheet shows level, *fresh*, *now* and the last 6 payouts – **forget** deletes a learned value. ⚙ → *Smart swap · S-wallets* explains it all and lists your S-wallets
- ⚠️ **An S-wallet must not run anywhere else** – not on another device and not in another app. Each device only knows its own wallets

**Boost · Popit Game**
- **Connect once per wallet:** wallet sheet → *Connect for Boost* → confirm in the AN Wallet (QR or *Open in AN Wallet*). This is a separate login for the game, not the mining key; it stays on your device and only allows actions in the Popit Game
- **Automatic:** with ⚙ → *Boost · Popit Game* on, the app claims – also for wallets that are not mining – the farm reward as soon as it is ready (5× a day), starts the next round and – if *Auto upgrade* is ticked – buys the next MamaBoard part when your boost covers the price (up to level 72)
- **By hand:** *Claim now* and *Upgrade MamaBoard* buttons in the wallet sheet, with farm progress (x/5), boost balance and the next part
- **In the tap row:** a small ring fills up until the next claim, *x/5* next to it; *+552 Boost* floats up when claimed
- **Boost only:** all wallets can stay OFF – background mode keeps running just for boost claims and upgrades, so the device stays cool
- **Login:** renews itself every hour while the app runs (wallet sheet shows *valid until*); if the app was completely off for more than 7 days, the tap row shows **⚠ Boost: connect again**
- **Boost LVL** of the Popit Game farm next to the heading in the wallet sheet
- Don't let another farm tool claim the same wallet at the same time

**Order and numbering**
- **Swap places by drag & drop:** hold a wallet's name for 1.5 s, then drag it onto another wallet (moving earlier just scrolls). **The number belongs to the position** – the top box is always *Wallet 1* – while each wallet keeps its colour
- **Fewer wallets keep the ones in front:** with *Wallets on this device* = 6 the first 6 are shown; the others are only hidden (pairing kept) and come back when you raise the number. ⚙ Settings lists hidden paired wallets

**Background mode (optional)** – keeps the app alive behind other apps and for boost claims: the round ☾ button in the header (next to ⚙), with a step-by-step setup (notifications, battery, Watcher, manufacturer settings) and a notification with a Stop button. For mining, keep the app in front with the screen dimmed to black (⚙ → *Extreme −100 %*)
- 📶 **Network-friendly with many wallets** – staggered starts and sessions, shared status reads, smart resubmission, late root/proof and endpoint failover
- 💰 **Today's NACKL next to every wallet**, rewards claimed automatically, per-epoch overview of sessions and payouts
- ⛏️ **See every result at a glance** – a gold-laden pickaxe for a confirmed session, a pickaxe bursting apart in slow motion for a failed one, a spinning $NACKL coin for every payout – right in the wallet's box, no pop-up messages covering the other wallets
- 🔒 **Your wallet key never leaves the AN Wallet** – no account, no ads, no tracking

<p align="center">
  <img src="docs/screenshots/NacklDigger-Android-phone.png" height="460" alt="Phone with four wallets, level and session dots">
  <img src="docs/screenshots/NacklDigger-Android-performance-test.png" height="460" alt="Performance test in the settings">
  <img src="docs/screenshots/NacklDigger-Android-background-mode.png" height="460" alt="Background mode setup in four steps: notifications, battery, Watcher, manufacturer setting">
</p>
<p align="center"><em>Phone with four wallets · performance test at hard 21 with GPU assist · background mode setup with the Watcher (demo values)</em></p>

<p align="center">
  <img src="docs/screenshots/NacklDigger-Android-effects.webp" width="860" alt="Wallet effects: confirmed session, failed session and payout">
</p>
<p align="center"><em>Results right in the wallet box: confirmed · failed · payout (demo values)</em></p>

## In 60 seconds

1. **Install** the APK from [Releases](https://github.com/NeoRider12/Nackl-Digger/releases/latest).
2. **Pair** your AN Wallet: tap a wallet → *Wallet Connect* → confirm the connection and the mining key in the AN Wallet.
3. After pairing the wallet **switches on by itself** (the power button stops and starts it) and the app taps for you – with *Fast* the 70 taps of a session take seconds instead of 2 minutes (70 taps count per epoch of ~5.5 min).
4. Best results: keep the app in front on the charger with ⚙ → **Dim screen while digging → Extreme −100 %**, and run ⚙ → **Performance test** before adding more wallets. **☾** keeps the app alive in the background (boost claims, short breaks).
5. The app **submits** each session and shows `✓ confirmed` or `✗ …`. **NACKL arrives** in your wallet a few minutes later – the app claims it for you.

## All features

**Mining**
- **2, 4, 6, 8, 10 or 12 wallets** on phones and tablets – as many as your device handles (see the performance test); tablet layouts 3 × 2 up to 4 × 3, phones scroll
- **Taps by itself** – every wallet taps automatically (the AUTO/MANUAL button is gone since 12 Dec 2026); *Fast* on the GPU by default, *Classic* every 1.7 s as an option
- **Power button per wallet** (top right): red standby glow when off, wallet-coloured shimmer when on, a fast-running ring while a restore runs
- **Clear status lines:** the current step (*root 1/2 · submitting*, *root ✓ · waiting for interval*, *proof 2/2 · submitting*, *premined · ready*, or *tapping · prev. proof 2/2* while the previous session is still being submitted); in the tap row what is happening right now; at the bottom times and the last payout
- **GPU assist** (on by default when a usable GPU is found, switch in ⚙): every tap is searched on the graphics chip – BLAKE3 like the Bee Engine, one compression per try. Self-test at start, every nonce is checked again on the CPU and in the engine, taps keep their real timestamp; on any error the CPU takes over. Each GPU tap is handed to the engine at exactly the position the engine expects (since 9 Dec 2026 – before, a mismatch made the engine re-compute such taps on the CPU, blocking the wallet for seconds to minutes; at difficulty 23 that cost 5–7 % of all taps as green rings, now none). A search that only timed out because the wallet's worker was busy is retried on the GPU. Two ways to the GPU:
  - **WebGPU** – Qualcomm Adreno, ARM Mali and Intel on Android 12+
  - **OpenGL ES 3.1** compute (native) – where the WebView blocks WebGPU, e.g. **Samsung Xclipse** (Galaxy A55) or Qualcomm/Mali phones below Android 12
  - Measured at hard 21: Tab S7 FE (Adreno 642L) ~125 MH/s · Galaxy A55 (Xclipse 530) ~100 MH/s · Tab A9+ (Adreno 619) ~60 MH/s · Redmi Note 7 (Adreno 512, Android 10) ~13 MH/s – one CPU core does ~1–2 MH/s
  - Header shows **GPU %** (how busy the GPU really is with tap searches) and **CPU %** averaged over a minute; ⚙ → Statistics shows GPU and CPU load since app start; the per-minute log line shows GPU/CPU taps, ⌀ ms per tap and temperatures
- **Multi-core:** without GPU every wallet computes its taps on its own CPU core; the engine is compiled once for all wallets
- **Performance test:** 1 wallet alone, then 2/4/6/8/10/12 wallets at once, plus the GPU, at the current difficulty – with a recommendation (*With GPU assist up to N*). Wallets that are ON are paused for the test and switched back on afterwards. The difficulty is known even with all wallets off (last value, read once at start); before the first pairing you can pick it yourself (*auto · 20–25*)
- **Epoch-aware:** shows taps, duration and time left; waits for the next epoch instead of starting a session that could not finish in time
- **Premining:** the next session is mined while the previous one is still being submitted. If the previous one was credited, the next goes out right after the new epoch starts – no epoch is lost to a slow network (Bee Engine patches by act / Goblin 😊). A premined session that can't be used after a failure is not counted as a second failure. With *Fast* taps the next session is premined only after the previous one sent its proof, so the proof isn't slowed down by tapping (automatic, never with *Classic*)
- **Premine: Auto / On / Off** (⚙ → *Premine*, default Auto): in a bad network a failed session also throws away the premined one, costing a second epoch. *Auto* looks at *Last hour: x % of the sessions confirmed* of all wallets on the device – below 50 % premining off, from 65 % on again, at most one switch per 20 min. Only with Fast that really taps fast (mean under 1.3 s per tap over 15 min); with Classic premining stays on, because a fresh session would need about 2 minutes just for its taps. While it is off, every running wallet shows a small red **⚡** at the start of its status line; the setting shows *Now on/off since HH:MM · last hour x % confirmed*. Basis: same-time tests on two tablets, 10/11 Dec 2026
- **Fast taps that don't jam:** *Fast* speeds up by how busy this device's GPU is, holds back gently while a proof is computed (fitted to the device), and waiting for a busy CPU no longer counts as a jam. While taps are held back the tap field says *Worker busy (proof) – taps resume by themselves*
- **Patient submitting:** root (up to 210 s) and proof (up to 240 s) are resent unchanged, also after the epoch has ended – the session still counts

**Background mode (optional)**
- Keeps the app alive with another app in front or the screen off – enough for boost claims, reward claims and short breaks
- ⚠ With the screen fully off for hours, it depends on the device: some throttle, and in our tests Samsung ended the app after 1–2.5 h even with *Unrestricted* battery. For mining through the night keep the screen on and dimmed to black (⚙ → *Extreme −100 %*)
- **☾ button** in the header: grey with ✕ = off, gold ring = on and waiting for a wallet, green = running, orange dot = a permission is missing
- Setup sheet with checklist: notifications, *no battery restrictions*, the optional **Watcher**, and the exact menu path for Samsung, Xiaomi/Redmi, Huawei/Honor, Oppo/Realme/OnePlus, Vivo, Asus and Tecno/Infinix/itel
- **Watcher:** checks every few minutes whether the app is still alive and starts it again if Android ended it. Needs *Display over other apps* (without it you get a notification to tap). It does nothing when you close the app yourself – swiped away, *Stop* in the notification or *Quit app*
- Permanent notification with live status, **Total NACKL today · yesterday** of all wallets and a Stop button; runs only while a wallet is ON

**When the network is busy**
- **Smart resubmission:** root and proof are signed once and resent unchanged on *queue full*, timeouts and gateway errors – the node recognises repeats instead of queueing copies
- **Late proof:** if a proof gets no answer within its 240 s lifetime, it is signed again and sent on (up to 720 s) instead of giving up and clearing the session on chain – that clean-up is one more message through the full queue and earns nothing. Side by side on two tablets: 79 of 96 late proofs accepted, about a third more confirmed sessions per wallet and hour – counted per epoch the gain is smaller, see *Late root* below for the combined measurement (engine patch [`0006`](bee-engine/0006-neorider-late-proof.patch))
- **Late root:** if a session root expires unanswered and the chain shows it never landed, it is signed again and sent on (up to 480 s) instead of giving up after 210 s – the work of that session is kept instead of mining a new one from scratch (engine patch [`0007`](bee-engine/0007-neorider-late-root.patch)). The price: a session that lands late counts in the next epoch, so the one after it waits an epoch longer – shown as a **grey ring** in the wallet's history dots and as *skipped* in the ✓ % tip. Measured on two tablets with swapped settings (30 Nov – 2 Dec, ~3,500 wallet epochs): with late root + late proof about **66 % of the epochs** a wallet was ON got a confirmed session, without both about 47 % – roughly 40 % more credited epochs, even though about a quarter of the epochs are skipped instead of ~15 %; failed sessions fell from ~30 % to ~5 %
- **Fresh token:** the block producer token is valid for 5 minutes; it is renewed before it expires, so sends aren't rejected as *token expired*
- **Knocks until it's in:** every submission goes to both endpoints and the active block producer at once and keeps knocking for up to 55 s; a slow answer is not cut off (it is often the one being accepted) – a new attempt simply runs alongside
- **Never stuck:** if the engine of a wallet stops answering, the session is closed and the engine rebuilt – the wallet keeps digging. If multi-core fails once, the next rebuild tries it again instead of leaving all wallets on one core until a restart
- **Shared pace for the block producer:** only the block producer answers *429 Too Many Requests* (several devices on one connection count together). All wallets of a device share one request budget for it that shrinks on every 429 and grows slowly again while it's calm – it settles just below the limit instead of swinging between full speed and brake. The endpoints and parallel connections are not throttled
- **Staggered starts and sessions:** wallets don't hit the node in the same second; premined sessions go out 12–27 s after the new epoch, with a fixed offset per wallet
- **Shared reads:** identical status requests of several wallets go out once
- **Two endpoints with failover:** `mainnet` and `mainnet-cf`
- **Self-healing:** reads the session state from the contract if the node's events don't arrive, clears a stuck session on chain, auto-restore after repeated failures

**Payouts**
- **Automatic claiming:** usually the next confirmed session of a wallet brings the payout. If none gets through in time, the app sends `get_reward` itself – from 3 epochs after the confirmed session, for a wallet that is **off** already from 2 – and repeats it until the chain shows that it ran. It can run alongside a session that is being submitted without disturbing it
- **NACKL today** next to every wallet name (current 24-h day)
- ⚙ → Statistics: **NACKL today · ≈ expected · yesterday** of all wallets on the device
- **Automatic log** (optional): saved to Downloads at 00:00 · 08:00 · 16:00
- **Per-epoch overview:** status, taps and NACKL received for every session; last payout with time on the main screen
- **Wallet sheet:** today's total, locked and unlocked balance

**Wallet effects**
- **Confirmed session:** a pickaxe with gold nuggets pulses in the wallet box, with the confirmed taps below it (`70 ✓`)
- **Failed session:** the broken pickaxe bursts apart in slow motion, with the reason below it (`✗ not confirmed`)
- **Payout:** an embossed $NACKL coin spins in the middle of the box, with the amount below it (`+0.56 NACKL`)
- Success and payout run 10 seconds, a failure 6 seconds; effects play one after another on the whole device (so they don't take GPU time from mining). Buttons underneath stay usable
- **Tristesse mode** (⚙): *Low* = no effects · *Mid* = also no animations · *High* = also all wallets grey
- Pop-up messages only for things that need you, like a wallet that has to be paired again
- **Wallet without payouts:** if a wallet's confirmed sessions bring no NACKL, it is not switched off any more – a notice over the wallet with a **Pair again** button shows it, and it disappears by itself as soon as a payout arrives
- **Taps counted:** if the contract counts fewer taps than were sent (device too slow for this many wallets at the current difficulty), the session dot turns into a **green ring** – run fewer wallets on that device
- **Session dots** (last epochs): green = confirmed with all 70 taps, **green ring** = confirmed but only part of the taps counted (e.g. 65/70 – the payout is a bit smaller), red = failed, **grey ring** = skipped – no session at all in that epoch because the one before landed late, in the next epoch (the price of late root/proof, see above). The exact count per epoch is in the wallet window, session table, column *Taps*
- **Wallet sheet:** *Status – ON/OFF since hh:mm*, *Taps today* and **Taps yesterday** (the previous 24-h day)
- **Device overloaded:** if the app freezes several times for seconds (too many wallets for the device, little memory), a hint under the header says so, with a **Performance test** button – or **Restart app** if multi-core stopped

<p align="center">
  <img src="docs/screenshots/NacklDigger-Android-portrait.png" height="520" alt="Tablet in portrait with six wallets">
  <img src="docs/screenshots/NacklDigger-Android-wallet-sheet.png" height="520" alt="Wallet sheet with level, today's and yesterday's NACKL and taps, and the epochs table">
</p>
<p align="center"><em>Tablet in portrait with six wallets · wallet sheet: level next to the name, NACKL and taps for today and yesterday, epochs with payout per session (demo values)</em></p>

<p align="center">
  <img src="docs/screenshots/NacklDigger-Android-legend.png" height="520" alt="Settings: What you see on a wallet – power button, S, clock for own run times, emergency light, tempo arrows, wallet strength, session dots and Ep, pickaxe and coin, level, boost, earliest swap">
  <img src="docs/screenshots/NacklDigger-Android-tap-speed.png" height="520" alt="Settings: Tap speed Fast with a scale (now, 15-minute mean, fastest tap of this device, 1.3 s limit) and Premine Auto with its scale: red below 50 %, green from 65 %, gold dot for the last hour, marks for the 24-h minimum and maximum">
</p>
<p align="center"><em>⚙ → <b>What you see on a wallet</b> explains every symbol, including the clock and the ⚡ · ⚙ → <b>Tap speed</b> with its scale (gold dot = now, white line = 15-min mean, grey tick = this device's fastest, orange = 1.3 s limit) and <b>Premine: Auto</b> (demo values)</em></p>

<p align="center">
  <img src="docs/screenshots/NacklDigger-Android-run-times.png" height="470" alt="Wallet sheet: Run times with two windows, 0–6 h and 15 h–end, a bar with the current time, Copy times">
  <img src="docs/screenshots/NacklDigger-Android-stats-chart.png" height="300" alt="Statistics chart: credited epochs % per hour (20–80 %) for today, the two days before and the 7-day mean, with marks where the 24-h epoch ended">
</p>
<p align="center"><em>Wallet sheet → <b>Run times</b>: own on/off windows per wallet · ⚙ → <b>Statistics</b>: credited epochs % per hour with crosshair and 24-h epoch marks (demo values)</em></p>

**Comfort & safety**
- Header with CPU load, **GPU %** (10-s mean), device temperature, **Pace** and **Ep** – the credited epochs of the last hour (epochs that began 80–20 min ago while a wallet was ON, results final; confirmed and skipped epochs count, green from 60 %, red below 40 %). It is lower than a session success rate because skipped epochs count too – it is what really pays. Without a full hour yet it shows *✓ ~xx%* (dashed) with today's sessions. Tap it for credited/skipped epochs, the trend (sessions in the last 15 min), the sessions of the last hour (what *Premine: Auto* uses) and of today. Tips show a countdown (*N s*) and close on tap. *Pace %* shows how much of what the wallets want to send to the block producer the shared budget allows – ~100 % with 1–2 wallets, much lower when many wallets share a tight line; great for comparing connections or VPN exits. ⚙ → *Statistics* (a fixed table, one line per value) keeps min/max of Net, Pace, battery temperature and difficulty since app start, today's and last hour's sessions, and shows what your connection tolerates at the block producer (*Line ≈ N/min*, measured with 5–6 wallets in 15–20 min). *Net %* (only in the statistics) counts every single submit answer including retries (*queue full*, 429, no answer) – with late root/proof it stays low even when sessions get through, so Ep is the number to watch
- Heat protection: switches the wallets off when the device gets too hot and **back on by itself once it has cooled down** (background mode stays active meanwhile); daily tap limit; optional off at the new 24-h epoch and back on after 1–16 h (− / +, default 8 h) – *Apply now* also uses it for the day already running; only wallets that were running (or stopped at the daily limit) come back, wallets already off stay in standby, S-wallets too. *Apply now* always works, also with the switch for the new epoch off
- **Own run times per wallet** (wallet sheet → *Run times*): up to 3 on/off windows in hours from the start of the 24-h epoch (0 h … *end*). A bar shows the windows and *now*, each window shows its real clock times for this epoch, and the tap row says when the wallet comes on (*On at 15:21 (own times)*). The power button overrides until the next switch time; with each new 24-h epoch the plan applies again. *Copy times* takes over the windows of another wallet. The daily schedule leaves these wallets alone, Smart swap, daily limit and heat protection keep their own rules; run times are part of the backup
- **Statistics chart** (⚙ → *Statistics* → *Credited epochs % per hour and 24h-epoch switches*): one point per full hour – the **Ep** value at that moment, on a scale from 20 to 80 % – for today, yesterday and the day before, plus the 7-day mean (dashed, with its total % in the legend). A short mark on each day's line shows where the 24-h epoch ended. Hold a finger on the chart and move sideways: today's value at that hour appears in gold on the left scale
- **Help on every symbol:** tap a chip, dot or small symbol (GPU %, CPU, Ep, strength %, tempo arrows, tap dots, ⇄ tag …) for a short explanation, hold buttons like *Earliest swap*; ⚙ → *What you see on a wallet* explains every element of a wallet card
- **Encrypted backup** of settings and all pairings, S-wallet marks, *Earliest swap*, own run times and the statistics chart (restore after reinstalling; Boost logins connect again). From Android 10 the uninstall dialog also offers *Keep app data*
- **App update** (⚙ → Backup): the button lights up when a newer release is on GitHub and downloads the APK
- **Quit app** (⚙ header, tap twice) closes the app completely – also when it's locked in the recent-apps view. The **back button** only sends the app to the background, it keeps mining
- **Balances:** locked/unlocked total of all wallets in ⚙ → *Statistics*, once an hour in the log
- **Temperature details** (tap the temperature): battery, CPU and GPU where readable, *Heat load* from Android (100 % = throttling)
- Optional screen dimming while digging, down to **Extreme (−100 %)**: fully black with the lowest backlight, a tap lights it up for 30 s / 1 / 5 / 15 min (ring timer in ⚙)
- Exportable log

The app ID was issued by the Acki Nacki team, and the app is shared with their permission.

## Network upgrade status

Live page showing how many Acki Nacki block keepers support the next node version, who still holds it back, when their epochs end – and **“Switch done”** as soon as the first keepers report the new version. Works for every future upgrade by itself:
**[neorider12.github.io/Nackl-Digger/upgrade.html](https://neorider12.github.io/Nackl-Digger/upgrade.html)** (data straight from `mainnet-cf.ackinacki.org/v2/bk_set_update`, refreshed every 60 s).

## Install

1. Download `NacklDigger-v1.0.x.apk` from **[Releases](https://github.com/NeoRider12/Nackl-Digger/releases/latest)** on your Android device.
2. Open the file. Android asks you to **allow installs from this source** (browser or file manager) – allow it once.
3. If *Google Play Protect* warns about an unknown app: tap *More details → Install anyway*. The app is not on the Play Store because Google does not allow mining apps there.
4. Optional: check the file against the `.sha256` checksum in the release.

**Update:** install the new APK over the old one – pairings and settings are kept.
**Before uninstalling:** ⚙ → *Backup* → *Save backup to Downloads*, so you can restore everything afterwards.

## FAQ

**Fast or Classic?**
Fast is the default: the GPU taps as fast as it safely can, so a session is ready in seconds. It pays the same per session as Classic (1 tap every 1.7 s), uses a bit more battery and warmth and only taps fast with the app in front. Fast is what lets *Premine: Auto* switch premining off in a bad network – with Classic premining stays on. If the GPU check at the first start fails (or GPU assist is off), Fast taps every 1.7 s like Classic. Either way the app only taps while the wallet is ON and a session can still finish in the epoch, and it stops at the network's daily limit of 12,000 taps per wallet. Run ⚙ → *Performance test* once to see how many wallets your device keeps up with.

**What does the red ⚡ on a wallet mean?**
*Premine: Auto* has switched premining off because less than half of the sessions in the last hour were confirmed. In such a network a failed session also throws away the premined next one – without premining the next session starts fresh, and with Fast taps that takes only seconds. From 65 % confirmed premining comes back on and the ⚡ disappears. ⚙ → *Premine* shows since when and the current share; *On* or *Off* there overrides the automatic.

**CPU shows 99 % (red) – is that bad?**
No. The CPU chip shows the busiest single thread, averaged over the last minute – not the whole phone. Each wallet builds a proof for every submission, which keeps one thread near 100 % for a few seconds while the other cores are mostly idle, so short peaks are normal. Only if it stays red for minutes *and* sessions fail or the phone gets hot, try fewer wallets.

**How many wallets can my device run?**
Open ⚙ → *Performance test* (about 25 s; wallets that are ON are paused for it). It measures CPU and GPU at the current difficulty and recommends how many wallets your device can run (up to 12). With GPU assist it calculates carefully – real search time per tap and room for the epoch start, when all wallets tap at once – so mid-range phones get a lower, realistic number. Start with fewer, add one wallet at a time and watch the ✓ rate, *Pace* and the GPU %. With 8 or more wallets keep an eye on the temperature in the header during the first hour – heat protection switches wallets off if the device gets too hot.

**Can I switch the screen off?**
For **boost claims** yes – with **☾** (background mode) the app keeps running. For **mining** through the night better not: it depends on the device – in our tests Samsung tablets ended the app after 1–2.5 h with the screen fully off, even with *Unrestricted* battery (exit reason in the log). Short breaks of up to an hour worked fine with GPU assist. Instead keep the app in front with **⚙ → Dim screen while digging → Extreme −100 %**: the screen stays on but fully black with the lowest backlight, best on the charger. Background mode asks once for notifications and *no battery restrictions*; on Xiaomi/Redmi, Samsung and some other brands also allow *Autostart* / *Never sleeping apps* – the setup sheet shows where to find it. Don't swipe the app away in the recent-apps list.

**The app keeps getting closed in the background – what can I do?**
First tap **☾** in the header (or ⚙ → *Set up background mode*) and tick off the checklist: notifications, *no battery restrictions*, the **Watcher** (starts the app again by itself) and the manufacturer setting shown there (*Autostart*, *Never sleeping apps* …). On Samsung, Nackl Digger may be missing from the *Never sleeping apps* list – then check that *App info → Battery* is set to *Unrestricted*, that is enough. If Android still ends the app, it is usually **memory**: every wallet runs its own engine and needs its own share of RAM, so 8–12 wallets on a phone with 3–4 GB can be too much while other apps are open. **Start fewer wallets** (e.g. 4 instead of 8) and close apps you don't need.
**Most reliable alternative:** leave the app in front with **⚙ → Dim screen while digging → Extreme −100 %**. The screen stays on but is fully black with the lowest backlight, so Android treats the app as in use and doesn't end it – a tap lights it up again. Best on the charger. The log shows free memory every 10 minutes (*Memory: … MB free*), warns with *Memory LOW* when Android may start ending apps, and – on Android 11 and newer – tells you after a restart why Android ended the app.

**What is Smart swap and when should I use it?**
If you have more wallets than slots that run well on a device (see the performance test), mark the extra ones as **S-wallets** (long press on the power button). They wait while your main wallets dig and take over automatically once a main wallet is above its *Earliest swap* value (default 6,000 taps today) and earns at least 15 % less than the S-wallet would – usually in the second half of the 24-h day. When a wallet reaches the daily limit, a free S-wallet takes over too. With *Earliest swap 12k* (wallet sheet) a wallet is never swapped out early. At the new day the main wallets come back. Important: an S-wallet must not be switched on on another device or in another app at the same time.

**Own run times – how do they work, and which hours are best?**
Wallet sheet → *Run times* → *Own times instead of the daily schedule*. Each window is set in hours from the start of the 24-h epoch (it is ~24.7 h long, so *end* is a bit later than 24 h); under each window you see the real clock times for the epoch running now. The wallet switches on at a window's start and off at its end; if you press the power button in between, your choice holds until the next switch time. The start of the epoch is fixed once per epoch from the long-term block time, so the clock times don't jump around. With *Copy times* several wallets get the same windows in two taps. For about 16 hours a day our pick is **1–7 h and 15 h–end**: the last hours of the 24-h epoch pay the most, the first hour and the middle (hours 8–12) the least (see *Why does a wallet earn less per session late in the day?* below). Never run the same wallet on two devices or in two apps at the same time.

**Nothing gets through – what can I try?**
Work through this list – most problems are solved by the first points:
1. **Update** to the latest APK and **restart the phone** (frees memory, fresh network connection).
2. **Start small:** 1–2 wallets first, add more only when they run well. Run ⚙ → *Performance test* and stay at or below the recommendation – without GPU assist about **4 wallets per device**.
3. **Close other apps**, especially games, browsers with many tabs and other mining apps. Never run the same wallet in two apps or on two devices at the same time.
4. **Keep the app in front**, best on the charger with **⚙ → Dim screen while digging → Extreme −100 %** – or set up **☾** completely (notifications, no battery restrictions, Watcher, Autostart).
5. **Give it time:** wait **at least 30 minutes** before judging. The network has busy phases where every app gets little through; the app keeps retrying and claims payouts by itself.
6. **Look at the header:** *Pace* far below 100 % (or many *429* in the log) → too many wallets for your connection; a hint *Device overloaded* → too many wallets for your device.
7. Still stuck? Send the log (⚙ → *Save log to Downloads*) in the [Telegram group](https://t.me/nackldigger).

**My sessions say "not confirmed" – is the app broken?**
Most likely the network is overloaded: the nodes accept the submission but cannot process it in time. This hits every mining app equally. In the header, *Ep* shows how many epochs of the last hour were credited – on tough network days 25–35 % is normal, on good days 60–80 %. Tap it to see how many sessions got through in the last 15 minutes, the last hour and today. The app keeps retrying, clears leftovers and claims payouts automatically – just keep digging. A premined session that had to be thrown away after a failure is not counted as a second failure.

**When does NACKL arrive?**
The contract pays an epoch when the same wallet gets its next session through (from the next-but-one epoch on), usually a few minutes later. If no further session follows (wallet switched off, failures), the app sends `get_reward` within the time window (about half an hour) and repeats it until it ran – for a wallet that is off it starts about 6–11 min after its last session landed. Tip: before closing the app for the night, keep it open a few minutes longer or tap `get_reward` in each wallet sheet.

**Do I have to pair again when payouts are missing?**
Usually not. *Pair again* first checks whether your mining key is still valid on chain and tells you if it is. A new pairing is only needed if the key was replaced (for example by pairing the same wallet on another device).

**Can I run the same wallet on two devices?**
No. Each wallet has one mining key per app – pairing it on a second device replaces the key of the first one.

**Many wallets / several devices on one internet connection?**
The nodes limit requests per internet connection, and all devices on it count together. When *429 Too Many Requests* piles up, all wallets of a device share a request budget for the block producer that adapts by itself (log: *Block producer pace: … requests/min*; ⚙ → *Statistics* shows *Pace* and *Line*). Devices behind different connections (or VPN exits) don't count together.

**How many wallets per device – what is the sweet spot?**
**With GPU assist** the device is rarely the limit any more: our Tab S7 FE runs **8 wallets at hard 21** with the GPU only ~10 % busy and ~80 % of the sessions confirmed even on busy network days. The limit is the **internet connection and the network** – all wallets of a device share one request budget (*Pace*), and devices on one connection count together. Add wallets step by step and watch the ✓ rate and *Pace*; spread many wallets over connections (or VPN exits). Rough GPU headroom for 8 wallets: Tab S7 FE up to hard 23–24, Tab A9+ up to hard 22–23.
**Without GPU** (CPU only) it's about **4 wallets per device** – at hard 21 often fewer: every +1 doubles the work per tap. At hard 21 a Galaxy Tab S7 FE ran 3–4 wallets fully on the CPU, a Tab A9+ 2–3 and a Redmi Note 7 none. Watch for **green rings** in the session dots (fewer taps counted). Our CPU-era tests (early November): a 5th wallet added only ~4 % sessions but took ~17 % from the four others, and from 6 wallets on the success rate dropped clearly.

**Which GPUs work for GPU assist?**
The app tries **WebGPU** first (Chrome/WebView allows it on Android 12+ for Qualcomm Adreno, ARM Mali and Intel; PowerVR from Android 16) and otherwise **OpenGL ES 3.1** compute – that covers e.g. Samsung Xclipse (Exynos) and older phones below Android 12. The log says at start which way is used (*GPU assist: on – … self-test passed*); ⚙ → *Performance test* shows the speed. If neither works, the app mines on the CPU as before.

**Why does a wallet earn less per session late in the day?**
Each 24-h day a fixed pot is shared by all miners: 22.5 % of the network's NACKL emission goes to miners (Popit tapping), currently roughly **0.9 million NACKL per day**. The emission falls smoothly by about 0.05 % per day (≈ 17 % per year, [tokenomics paper](https://tokenomics.ackinacki.com/)), so the pot gets a little smaller every day. Two things decide what a session gets: a **fixed curve by the taps the wallet already has that day** (Miner contract), and **how many wallets are mining at that moment and how fresh they are**, because they all share the same pot.

Measured over 23 Nov – 2 Dec 2026 (~12,800 payouts; per wallet and day, with the hour of the day taken out): full value up to ~3,000 taps, then about 94 % at 4.5k, 86 % at 5.5k, 72 % at 6.5k, 55 % at 7.5k, 40 % at 8.5k, 29 % at 9.5k, 19 % at 10.5k and 13 % at 11.5k. Smart swap and the daily schedule use this curve (since 2 Dec; before it was a raw four-day average that still contained the midday dip, about 10 % lower between 4.5k and 6.5k). The hour of the day matters on its own: sessions in the last 3–4 hours of the 24-h day paid 8–19 % more, the first hours 6–13 % more, the middle of the day about 5 % less. Late in the day most miners are already worn out, so a lot is left for the few fresh wallets: 8 wallets started 10 hours late (27/28 Nov) earned about the same NACKL per wallet with ~90 sessions as wallets mining all day with ~155 – their late sessions still paid 1.2–1.3× their fresh morning value at 6k taps. How big that effect is depends on how many fresh wallets mine late, so it can change from day to day. The app's Smart swap and daily schedule only use the tap curve. A refit over 23 Nov – 8 Dec 2026 (27,090 payouts, counted per hour of the 24-h epoch, first hour = 100 %) shows the hour effect even stronger: hours 1–7 paid 7–9 % more, the middle (hours 8–12) only 1–3 % more, hours 15–18 9–13 %, hours 19–21 17–27 % and the last hours 35–44 % more. Never switch the same wallet on in two apps or on two devices at the same time.

![Payout per session vs. taps that day, hour of the day taken out: flat up to ~3,000 taps, then falling to ~80 % at 6k, ~40 % at 8.5k and ~19 % at 10.5k](docs/daily-curve.svg)

**Restore – when?**
If a wallet keeps failing while others succeed: wallet sheet → *Restore*. It clears an old session on chain and reconnects. The app also does this by itself after repeated failures, and it rebuilds a wallet's engine by itself if that stops answering.

## Security and privacy

- Your wallet's private key **never leaves the AN Wallet**. The app only holds its own mining key pair, stored in the **Android Keystore**.
- No account, no telemetry, no ads. The app talks only to the Acki Nacki endpoints (`mainnet.ackinacki.org`, `mainnet-cf.ackinacki.org`, `app-backend.ackinacki.org`) and, only if your network's DNS can't resolve them, to Cloudflare DNS (`1.1.1.1`).
- Backups are encrypted with your password (AES-256-GCM, PBKDF2).

See [PRIVACY.md](PRIVACY.md).

## Feedback

Questions, tips, logs and testing: **[t.me/nackldigger](https://t.me/nackldigger)** (Telegram group).

Questions, bug reports, ideas: open an [issue](https://github.com/NeoRider12/Nackl-Digger/issues) or write on Telegram to **@NeoRider1**. A log helps a lot: ⚙ → *Save log to Downloads*.

## Licenses

- The app includes **Bee Engine 6.0.0** by GOSH TECHNOLOGY LTD., **modified**, licensed under the **GNU AGPL-3.0**. The modifications (patches by act / Goblin 😊 and by NeoRider), the license text and build instructions are in [`bee-engine/`](bee-engine/).
- App code and logo © NeoRider. All rights reserved unless stated otherwise.
- Acki Nacki and NACKL are names of their respective owners. This is a community app, not an official Acki Nacki product.

## Disclaimer

Provided as is, without warranty. Mining results depend on the Acki Nacki network; under heavy load not every session gets confirmed. Use at your own risk.

---

*Android only – there is no Windows or desktop version, and none is planned. Android runs the miner quietly and very efficiently, especially with GPU assist.*
