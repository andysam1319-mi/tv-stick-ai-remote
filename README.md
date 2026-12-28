English | **[繁體中文](README.zh-TW.md)**

# Turning an Old TV Stick into a Voice-Controlled Smart Device

> Use Tailscale + ADB to let an AI assistant (Muse) operate a Xiaomi TV Stick remotely —
> then add one open-source app so an iPhone can AirPlay to that Android TV stick.
> Built entirely from devices already at home. Total cost: $0.

![The TV stick's apps screen](tv-apps.jpg)
*The Xiaomi TV Stick driving a projector, captured remotely via ADB.*

## Why

Two community posts inspired this: one turned an old phone into a desktop companion for Muse, another used Tailscale + Android wireless debugging so Muse could operate an old tablet. I had a first-generation Xiaomi TV Stick and a budget projector lying around, so I applied the same idea to my TV setup.

## The original frustration

When I bought the projector, its only trick was this: the phone joins the projector's own Wi-Fi and mirrors its screen to it. But there was a fatal catch — **once the phone mirrors that way, it can't hold a Bluetooth connection to a speaker or earphones; it keeps dropping**. Big picture meant listening to the projector's terrible little built-in speaker. Picture or sound — I could only ever pick one.

The turning point was plugging in the Xiaomi TV Stick and adding iMirror to it: receiving the picture moved from the phone to the stick, so the phone is free again, and the stick connects to the Bluetooth speaker itself, so the sound goes to the good speaker. The same stick now takes **casting from Android phones (Chromecast) and mirroring from iPhones (AirPlay)** — both doors open.

And the part I like most: neither the stick nor the projector is new. Old gear, switched back on with capabilities it never had.

## What it does now

- I can say **"open YouTube"** or **"play aespa"** to my AI assistant from the couch, and it actually presses the buttons — no remote hunting.
- My **iPhone screen mirrors** to the projector, with audio routed to a Bluetooth speaker instead of the projector's weak built-in one.

![The projector lighting up my room at night](room.jpg)
*The finished setup in my room — the projected image on the left, the jellyfish-shaped Bluetooth speaker in the middle, and the projector itself glowing on the right.*

## Architecture

```
iPhone / me ──voice commands──▶ AI assistant (Muse)
                                   │  Tailscale private network
                                   ▼
                            Xiaomi TV Stick (ADB)
                              ├─▶ Projector (big picture)
                              └─▶ Bluetooth speaker (good sound)
```

Key idea: the projector runs closed firmware and can't be modified, so the **TV stick is the brain and the projector is just a display**. The stick is a regular Android TV device — Developer Options and ADB are official doors. No flashing, no root.

## Steps

1. **Build the private network**: install Tailscale on the TV stick, the phone, and the AI's machine; join them to the same tailnet.
2. **Enable ADB**: on the stick, tap the build number 7 times (Settings → About) to unlock Developer Options, then turn on USB debugging. When the AI connects for the first time, approve the on-screen authorization prompt.
3. **Voice control**: from then on the AI can launch apps, send remote-control key events, and grab screenshots to verify what's on screen. I keep a dedicated chat room as the "remote room" for voice commands.
4. **iPhone mirroring**: the stick speaks Chromecast, the iPhone speaks AirPlay — they can't talk directly. Sideload the open-source [iMirror](https://github.com/prat3ik/iMirror) as an AirPlay receiver (free, no ads, no time limit), then pick it from the iPhone's Screen Mirroring menu.

## Two gotchas worth knowing

- **The stick falls asleep and drops off the network.** The factory screen timeout is 15 minutes; once it sleeps, Tailscale disconnects and the AI can't reach it. Fix: enable "stay awake while plugged in", set Tailscale as an always-on VPN, and add it to the battery-optimization whitelist. It has stayed online ever since.
- **Mirroring can't play streaming video.** YouTube/Netflix playback over AirPlay mirroring stalls because of DRM. That's copy protection, not a bug. The working split: **streaming plays in the stick's native apps** (best quality, Bluetooth audio), while **mirroring is for photos, your own videos, and showing your phone screen**.

## Safety boundaries (written down on purpose)

- **ADB is powerful: it can type, press buttons, take screenshots and install apps. Only authorize machines you trust.** I always handle logins and payments myself with the remote.
- Authorization can be revoked at any time; **turn off debugging or Tailscale and the connection dies instantly**. Control never leaves the owner.
- Tailscale is a private encrypted network with no open ports — nothing is exposed to the public internet.
- **Only approve authorization prompts from machines you recognize.** If a debugging prompt appears and you didn't just initiate that connection, deny it.
- **Protect your Google account** — it is the key to the whole private network. Keep two-step verification on.
- **Install APKs only from official sources**: get iMirror from its GitHub page, not from random APK download sites.
- **Factory-reset before the device changes hands.** If you give away or sell the stick, wipe it first so no authorizations survive.

## Tools (all free)

- [Tailscale](https://tailscale.com) — private network
- Android platform-tools (ADB) — official developer tools
- [iMirror](https://github.com/prat3ik/iMirror) — open-source AirPlay receiver
- Muse (AI assistant) — command understanding and execution
- The official **Google TV app** also pairs nicely: phone-microphone voice search and phone-keyboard typing make finding content much faster.

## Cost

**$0** — an old TV stick, a budget projector, and a Bluetooth speaker I already owned.

> Bonus: I later built a custom virtual remote (a mobile web page) on top of the same channel — details omitted, it's a recipe of its own.

---

*Build log, 2026-12-28. Hardware: Xiaomi TV Stick (1st gen, Android 10) + LGS HD02 T6 projector.*
