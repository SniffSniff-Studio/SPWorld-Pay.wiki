# SPWallet documentation

**SPWallet** is a Fabric client mod for managing your SP and SPm bank cards right inside Minecraft: check balances, transfer AR and pay by signs and QR codes without leaving the game.

The mod works only on `sp.spworlds.ru` and `spm.spworlds.ru`.

> AR (алмазная руда, diamond ore) is the currency of SP servers. The server and its chat are in Russian, so a few in-game messages below are quoted in Russian.

**Contents:** [Installation](#installation) · [Adding cards](#adding-cards) · [Wallet and transfers](#wallet-and-transfers) · [Sign payments](#sign-payments) · [QR codes](#qr-codes) · [Balances on the HUD](#balances-on-the-hud) · [Incoming money notifications](#incoming-money-notifications) · [Sounds](#sounds) · [Settings](#settings) · [FAQ](#faq) · [For developers](#for-developers-debugging)

> 🔒 **Security.** Card tokens are stored **only on your computer**, in `config/spwallet-cards.json`, and are sent only to the official SPWorlds API for requests you make: balances, transfers, looking up a player's cards. The file is not encrypted — **never share it with anyone**: a token is enough to transfer AR from your card.

> 🛡️ **SP administration.** We, the developers, contacted the SP administration and gave them the mod's source code in advance so they could review it. The source code is also open to everyone on [GitHub](https://github.com/Foxanto/SPWallet).

---

## Installation

### Requirements

| | Version | Where to get it |
|---|---|---|
| Minecraft | 1.21.11 | |
| Fabric Loader | 0.18.0 or newer | [fabricmc.net](https://fabricmc.net/use/installer/) |
| Fabric API | 0.141.0 or newer | [Modrinth](https://modrinth.com/mod/fabric-api) |
| owo-lib | 0.13.0 or newer | [Modrinth](https://modrinth.com/mod/owo-lib) |
| Mod Menu | optional | [Modrinth](https://modrinth.com/mod/modmenu) — opens the settings from the mod list |

YACL (the config library) is already bundled with SPWallet, you don't need to install it separately.

### How to install

1. Install Fabric Loader for Minecraft 1.21.11.
2. Download SPWallet:
   * from [Modrinth](https://modrinth.com/mod/spwallet-pay) — handy with Modrinth App or Prism Launcher, which will offer updates on their own;
   * or from the [Releases](https://github.com/Foxanto/SPWallet/releases) page on GitHub.
3. Put `spwallet-….jar`, Fabric API and owo-lib into the `mods` folder.
4. Launch the game and join SP or SPm.

Download `spwallet-<version>.jar`, **without** `-sources` in the name: `sources` is the source code, the game won't load it.

### Where the mod keeps its data

| File | Contents |
|---|---|
| `config/spwallet-cards.json` | saved cards with their tokens, and favourites |
| `config/spwallet.json5` | settings |
| `config/spwallet/audios/` | your own sounds, see [Sounds](#sounds) |

To move your cards to another computer, copy `spwallet-cards.json`.

---

## Adding cards

Cards are added through the SPWorlds website, you never need to type a token by hand.

1. Join the server the card belongs to **and stay online**: the token message arrives in chat.
2. Open the wallet on the website:
   * SP — https://spworlds.ru/sp/wallet
   * SPm — https://spworlds.ru/spm/wallet
3. Click the **Share** button («Поделиться») on the card you want.
4. In the **Share card** window, under **API**, click **Generate a new API token** («Сгенерировать новый API токен»).
5. The server sends you a private chat message:

   ```
   [Card name] Управление картой [Копир. токен] [Копир. айди]
   ```

6. SPWallet opens the **Add card** screen by itself. Click **Yes** and the card appears in the wallet.

> ⚠️ If this card is already connected to another bot or mod, you will most likely have to update the token there too after generating a new one.

* The card is saved for the server you are on: SP and SPm cards are kept separately.
* A card that is already saved is not offered again.
* If the prompt gets in the way, turn off **Offer to save cards** in the [settings](#settings).

### Deleting a card

Every card in the wallet list has a delete button. The card is removed **from the mod only**: nothing happens to it on the website or the server, and you can always add it again.

### Card number

The number is shown in grey next to the card name. Clicking it copies the number to the clipboard, handy for sending it to another player.

---

## Wallet and transfers

### Opening the wallet

Press **`Z`** on SP or SPm. The key can be changed in Options → Controls → **SPWallet**.

* **Left** — your cards with balances and the SP / SPm switch.
* **Right** — the transfer form.
* The **⚙** button opens the [settings](#settings).

On other servers the wallet doesn't open, and the mod tells you to join SP/SPm.

### Transfer by card number

1. Pick the card you pay **from** on the left.
2. In the **By number** tab, enter the recipient's card number, the amount and, optionally, a comment.
3. Click **⇄ Transfer**.

A card number is exactly 5 characters: digits or capital letters, for example `79907` or `FURRY`. Lowercase letters in the number field become uppercase automatically.

After a successful transfer the mod tells you how much was sent and where, and plays the payment sound (you can change it, see [Sounds](#sounds)).

### Transfer by nickname

You don't need to know the card number.

![Transfer by nickname](https://cdn.modrinth.com/data/OQaJ0vQ2/images/fc4cee5de2a2871caee9e4f558a4631fe6144359.gif)

1. Open the **By nickname** tab.
2. Enter the player's nickname and click **Find**.
3. The mod lists that player's cards — pick the one to send to.
4. Enter the amount and click **⇄ Transfer**.

If the player has no cards or doesn't exist, the mod says so. A nickname is Latin letters, digits and `_`, up to 16 characters.

### Click a player to pay

Hold **Shift** and **right-click** a player: the wallet opens in the **By nickname** tab and starts looking up their cards right away.

Shift here is a separate key, **Wallet: right click modifier**. By default it shares the key with sneaking, so Minecraft highlights it as a conflict. That's fine: both work. If you unbind the modifier, a plain right-click without Shift will trigger it, which usually gets in the way on the server.

### API limits

The SPWorlds API allows **200 requests per minute**. Opening the wallet costs one request per saved card. If you see the "DDoS protection has triggered" error, wait a minute and try again.

---

## Sign payments

Hold **Shift** and **right-click** a shop sign: the wallet opens with the recipient, amount and comment already filled in. Check the details and click **⇄ Transfer**.

![Sign payment](https://cdn.modrinth.com/data/OQaJ0vQ2/images/930e1a730036edaed559f3bddbbae967ba19986e.gif)

> The mod **never transfers anything on its own**. A sign only fills in the form; the money goes when you click the button.

Regular and hanging signs both work. The mod reads both sides, starting with the one you are facing.

### For sellers: how to write a sign

No special format is required, signs can look however you like. **The main thing is to include a card number or a player nickname.** Ideally add the amount and a comment too: then the buyer only has to click **Transfer**.

#### The simple way

The mod understands signs the way shops usually write them. Lines can go in any order:

```
Оплата картой:
79907
100 АР
за алмазы
```

Each line is one of:

| Line | Example |
|---|---|
| recipient with a label | `Карта: 79907`, `Перевод Foxanto`, `Card: 79907` |
| label only | `Оплата картой:`, `Card:` — the recipient is then on another line |
| amount | `100 АР`, also inside a line: `for diamonds - 100 AR` |
| bare recipient | `79907`, `FURRY`, `Foxanto` |
| decoration | `==-Shop-==`, `~~~~~` — ignored |
| anything else | becomes the comment |

Recognised labels (Russian in any grammatical case): `карта`, `карты`, `карте`, `карту`, `картой`, `карточка`, `счёт`, `перевод`, `переводом`, `оплата`, `ник`, and in English: `card`, `account`, `transfer`, `nick`, `pay`. The amount is written with `АР`, `AP` or `AR`.

A label doesn't have to fit on the same line as the number:

```
Оплата
картой:
70701
```

#### With the `#SPW` marker

With a marker in the first line, the whole sign is read as one line:

```
#SPW Nick 100 AR comment
```

The `#SPWP` marker is kept for signs in the format of the old SPWorlds Pay mod:

```
#SPWP
79907
100 АР
comment
```

#### When a sign won't work

A sign counts as a payment sign only if it **has a recipient** (a card number or a nickname) **and** at least one of: a marker, a label next to the recipient, an amount with "AR". This way the mod doesn't intercept clicks on ordinary signs.

### Number or nickname?

* Five **uppercase** characters (`79907`, `FURRY`) are a card number.
* Anything else is a nickname.

A letter number like `FURRY` could also be someone's nickname, so the mod asks the API whether such a player exists. If they do, the form switches to **By nickname** with the card of that number already selected. You can always switch the tab back by hand.

Sign payments can be turned off in the [settings](#settings).

---

## QR codes

SPWallet can read QR codes drawn on maps (the Minecraft map item).

![Scanning a QR code](https://cdn.modrinth.com/data/OQaJ0vQ2/images/644ebcca1470b9022eef46a5a50f9ac77840bb95.gif)

### How to scan

* **Map in an item frame:** hold **Shift** and **right-click** the frame.
* **Scan QR code key:** unbound by default. Bind it in Options → Controls → **SPWallet**. The key reads the map in your hand, or the whole screen if you aren't holding one. This also reads codes spread across several maps.

### What happens after a scan

| QR code contains | What the mod does |
|---|---|
| a transfer, e.g. `Card 79907` or `Transfer Nick 100 AR for diamonds` | opens the wallet with the transfer filled in |
| a link `https://…` | offers to open it (the usual Minecraft prompt: open, copy, cancel) |
| any other text | shows it in chat, visible only to you; click to copy |

Just like with signs, the mod **never transfers anything on its own**: the money goes only when you click **⇄ Transfer**.

### For sellers: how to make a payment QR code

The text inside the QR code is written the same way as on a [sign](#sign-payments):

```
Card 79907
Transfer Foxanto 100 AR for diamonds
```

or on several lines:

```
Card: 79907
100 AR
```

Generate a QR code with this text in any generator and draw it on a map. A map is only 128 × 128 pixels, so keep the text short: the less text, the bigger the squares and the more reliable the scan.

QR codes can be turned off in the [settings](#settings).

---

## Balances on the HUD

### Card panel in the inventory

When you open your inventory, **all** saved cards with numbers and balances are shown next to it.

* **★** on a card — add it to favourites (shown on the HUD while playing).
* **⇄** — move the panel to another side of the inventory.
* Drag the panel by its header to put it anywhere.
* **✎** — open the screen for moving HUD elements.

### Favourite cards on the HUD

Cards starred with **★** are shown with their balances while you play.

* You can star as many as you like; stars are shared between SP and SPm.
* With no favourites there is no HUD panel at all.
* Balances refresh once a minute and are requested only for favourite cards, so the rest don't use API requests.

### Moving things around

In the [settings](#settings), click **Move the HUD elements** (or **✎** on the inventory panel). Drag the balance panel and the notifications with the mouse; **Esc** saves, **Reset** puts them back.

All of this can be turned off in the [settings](#settings): **Balances on the HUD** and **Cards in the inventory**.

---

## Incoming money notifications

When AR arrives on your card, the mod shows a notification with a sound:

![Incoming AR](https://cdn.modrinth.com/data/OQaJ0vQ2/images/b2d7559a37496c686cfd4f4aa8e2f272a70c953b.gif)

```
Money in: Main
+100 AR
balance 1500 AR
```

### How it works

The SPWorlds API has no transaction history yet, so the mod checks your cards' balances every 5 seconds and tells you when one goes up. Because of that:

* you see **how much** came in, but not **from whom**;
* two transfers between checks arrive as one notification;
* the first check after joining only remembers the balance, with no notification;
* your own transfers lower the balance and don't trigger notifications.

### Notification settings

In the [settings](#settings), **Incoming money** section:

| Option | What it does |
|---|---|
| Incoming money notifications | turn them on or off entirely |
| Check every | 5 to 60 seconds |
| Incoming money sound | turn the sound on or off |
| Choose the incoming money sound… | see [Sounds](#sounds) |

**For a single card:** in the wallet, under a card's star there is a **♪** button. Crossed out means notifications are off for that card, and it isn't checked at all.

**Move the notification:** **Move the HUD elements** in the settings. By default it's in the bottom left.

### How many requests it costs

Each check is one API request per card of the current server. The API allows 200 requests per minute, and the mod never uses more than 150 for checks. At 5 seconds that covers up to 12 cards; with more cards, checks automatically become less frequent.

---

## Sounds

The mod has two sounds: **payment** (after a successful transfer) and **incoming money** (with the [notification](#incoming-money-notifications)).

### Choosing a sound

In the [settings](#settings), click **Choose the payment sound…** or **Choose the incoming money sound…**. Clicking a sound in the list picks it and plays it. The **Sound volume** slider is there too; the game's **Interface** volume slider applies on top of it.

### Built-in sounds

SPWallet chime, SP website notification, experience orb, level up, bell, amethyst chime, villager agrees.

### Your own sounds

| Source | What to do |
|---|---|
| `config/spwallet/audios` folder | put `.ogg` or `.wav` files there. **Open audios folder** opens it, **Refresh** rereads it without restarting the game |
| resource pack, files | `.ogg` in `assets/spwallet/sounds/custom/`, no `sounds.json` needed |
| resource pack, events | any event in the `spwallet` namespace of your own `sounds.json` |

A resource pack can also just replace the default sound as `spwallet:payment_success`.

New resource pack sounds appear in the list after reloading resources (**F3 + T**). If the chosen sound disappears (file deleted, resource pack disabled), the default one plays.

---

## Settings

There are two ways to open the settings:

* the **⚙** button in the wallet;
* **Mod Menu**: Mods → SPWallet → the settings icon (requires [Mod Menu](https://modrinth.com/mod/modmenu)).

### Behaviour

| Option | Default | What it does |
|---|---|---|
| Offer to save cards | on | offers to add a card from the card management message, see [Adding cards](#adding-cards) |
| Sign payments | on | Shift + right-click a sign, see [Sign payments](#sign-payments) |
| Click a player to pay | on | Shift + right-click a player, see [Wallet and transfers](#wallet-and-transfers) |
| QR codes on maps | on | see [QR codes](#qr-codes) |
| Payment sound | on | sound after a successful transfer, see [Sounds](#sounds) |
| Force GUI scale | on | while the wallet is open, GUI scale is forced to 2, the scale the screen is laid out for |

### Display

| Option | Default | What it does |
|---|---|---|
| Theme | Dark | Dark or Light, changes right away |
| Balances on the HUD | on | favourite cards while playing, see [Balances on the HUD](#balances-on-the-hud) |
| Cards in the inventory | on | card panel next to the inventory |
| Inventory panel side | Right | Left, Right, Top, Bottom or Free (if dragged) |
| Move the HUD elements | | drag the balance panel and notifications with the mouse |

### Incoming money

See [Incoming money notifications](#incoming-money-notifications).

### Keys

Options → Controls → **SPWallet**:

| Action | Default |
|---|---|
| Open wallet screen | `Z` |
| Wallet: right click modifier | `Left Shift` |
| Scan QR code | unbound |

---

## FAQ

#### Can I get banned for this mod?

We, the developers, contacted the SP administration and gave them the mod's source code in advance for review. The mod only uses the official public SPWorlds API, the same one bots use. The source code is open on [GitHub](https://github.com/Foxanto/SPWallet), so anyone can check it.

#### Will there be versions for other Minecraft versions, Forge or NeoForge?

The mod is always updated to the Minecraft version the SP and SPm servers run on. Forge and NeoForge support isn't planned for now. If enough players ask, we can add it, but updates would then take longer.

#### Where can I ask a question?

For now, only in [Issues](https://github.com/Foxanto/SPWallet/issues) on GitHub.

#### The wallet doesn't open on `Z`

* Make sure you are on `sp.spworlds.ru` or `spm.spworlds.ru`. The wallet doesn't work on other servers.
* Check whether another mod uses `Z`: Options → Controls, conflicting keys are highlighted in red.

#### "Balance: Error!" / "DDoS protection has triggered"

* Wait a minute: the SPWorlds API allows 200 requests per minute. With many cards and incoming money notifications on, the limit runs out faster.
* If the error persists, the card's token may have changed (for example, it was reissued on the website). Delete the card from the mod and add it again.

#### The mod doesn't offer to add my card

* Check that **Offer to save cards** is on in the [settings](#settings).
* When generating the token on the website, you must be in game on the same server (SP or SPm) as the card.
* A card that is already saved is not offered again.

#### A sign doesn't work

* Hold **Shift** (the modifier) and **right-click**.
* The sign needs a recipient and at least one of: a label (`Card:`), an amount with `AR`, or the `#SPW` marker. See [Sign payments](#sign-payments).

#### Minecraft highlights Shift as a conflict

That's expected: the mod's modifier and sneaking share a key and both work at the same time.

#### Can the mod send money without me knowing?

No. Signs, QR codes and clicking a player only fill in the form. A transfer is sent only when you click **⇄ Transfer**.

#### Found a bug / have an idea

Open an [issue](https://github.com/Foxanto/SPWallet/issues) on GitHub. If it's about a sign or a QR code, attach the log from [debug mode](#for-developers-debugging).

---

## For developers: debugging

### Debug mode

Debug mode lets you check the interface and sign parsing without an SP account and without touching the real API.

**How to turn it on:**

* **In the regular mod** — set `isDebuging: true` in `config/spwallet.json5` and restart the game.
* **From source** — running `./gradlew runClient` or `./gradlew runClientGameTest` turns it on automatically.

**What changes:**

| | Normal mode | Debug mode |
|---|---|---|
| Where the wallet opens | SP/SPm only | any server and singleplayer (as SP) |
| Cards | your saved cards | test cards, if none are saved |
| API requests | real | **not sent at all**, balances and numbers are fake |
| Signs | | both sides and the parse result are written to the log |
| QR codes | | the decoded text is written to the log; scanning works outside SP too |

> ⚠️ In debug mode the mod makes **no real requests at all, including transfers**: **Transfer** shows success, but no AR is sent. Don't turn it on if you use the wallet for real. Use a separate launcher profile for debugging.

**Where to find the log:** `logs/latest.log` in the game folder. It shows why a particular sign or QR code didn't work, and it's what to attach to an [issue](https://github.com/Foxanto/SPWallet/issues).

### Test build (gametest)

The [`src/gametest`](https://github.com/Foxanto/SPWallet/tree/main/src/gametest) folder holds Fabric client game tests. They launch real Minecraft with the mod in debug mode, open screens, place signs, play sounds and save screenshots. No SP account or API access is needed.

```bash
./gradlew runClientGameTest
```

The game opens by itself, runs the tests and closes. Screenshots end up in `build/run/clientGameTest/screenshots/`: handy for checking the interface by eye, for example after changing a layout or the theme.

| Test | What it checks |
|---|---|
| `ScreenGameTest` | opens every screen of the mod and checks the interface was built; the mod's keys in Controls; switching to **By nickname** for a letter card number |
| `OverlayGameTest` | the inventory card panel on every side, balances on the HUD, the light theme, the HUD position editor, the incoming money notification |
| `SignPaymentGameTest` | parsing sign text in every supported format |
| `HangingSignGameTest` | places a regular and hanging signs in a world and reads both sides |
| `SoundGameTest` | sounds from every source: built-in, resource pack, `.ogg` and `.wav` in the audios folder; the sound picker screen |

The "interface was built" check matters: owo-lib catches layout errors and only shows a toast, so a broken screen looks empty instead of crashing the game.

Not covered by tests: clicking interface elements (copying the card number and so on) and the `/spwapi` command.

### The `/spwapi` command

```
/spwapi <card> [endpoint]
```

A plain GET request to the SPWorlds API on behalf of a saved card. It's there to see **the exact server response and its format**, so the code can parse it correctly. The command prints the HTTP status and the raw response body into chat, unprocessed.

The default endpoint is `card`, and `accounts/me` is in the suggestions, but any endpoint that answers GET works.

Why it matters: the [official API docs](https://github.com/sp-worlds/api-docs/wiki) don't always match reality. For example, the docs say `accounts/me` has a `city` field (an object or `null`), while the API actually returns `cities`, an array. Before writing code for a new endpoint, check its response with this command.

* It's a client command: nothing is sent to the Minecraft server, and only you see the output.
* The command **ignores debug mode** and always calls the real API.
* The token is **not printed**, but the `accounts/me` response contains your account data, so don't show it on stream.
* The response has a **[copy]** button.

### Building from source

```bash
./gradlew build
```

The jar ends up in `build/libs/`. Requires JDK 21 or newer. More in the [README](https://github.com/Foxanto/SPWallet#readme).
