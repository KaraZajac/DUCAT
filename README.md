<p align="center">
  <img src="docs/mascot.png" width="200" alt="The DUCAT maneki-neko, holding a Monero coin">
</p>

# DUCAT

A peer-to-peer proximity commerce protocol: **Veilid** for transport, **Monero**
for settlement, **no operator in between**. There is no DUCAT server anywhere —
contacts, messages, bills and receipts are DHT records and end-to-end sealed
payloads, and every phone runs a full Veilid node, giving back the routing and
storage it takes.

**[`ducat-protocol.md`](ducat-protocol.md) is the specification** and the primary
artifact here. Everything else exists to keep it honest.

## Install

**Android** — phone browser, newest build, no release page to navigate:

    https://github.com/KaraZajac/DUCAT/releases/latest/download/app-arm64-v8a-debug.apk

Use `armeabi-v7a` only for phones older than about 2016; `x86_64` is for emulators.

**DUCAT on a desktop** — the same application on a bigger screen, and a shopkeeper's window:

| | |
|---|---|
| Linux | [`.deb`](https://github.com/KaraZajac/DUCAT/releases/latest/download/ducat-linux-x64.deb) · [`.rpm`](https://github.com/KaraZajac/DUCAT/releases/latest/download/ducat-linux-x64.rpm) · [AppImage](https://github.com/KaraZajac/DUCAT/releases/latest/download/ducat-linux-x64.AppImage) |
| Windows | [`.msi`](https://github.com/KaraZajac/DUCAT/releases/latest/download/ducat-windows-x64.msi) · [setup `.exe`](https://github.com/KaraZajac/DUCAT/releases/latest/download/ducat-windows-x64-setup.exe) |
| macOS (Apple Silicon) | [`.dmg`](https://github.com/KaraZajac/DUCAT/releases/latest/download/ducat-macos-arm64.dmg) |
| macOS (Intel) | [`.dmg`](https://github.com/KaraZajac/DUCAT/releases/latest/download/ducat-macos-x64.dmg) |

A native window over the same Rust the phone runs — nothing to install
first. They are unsigned: Windows will warn on first open, and on a Mac,
right-click the app and choose Open the first time.

**Debug-signed, stagenet only.** Not for real money.

## Setting up takes about a minute

Six steps, no account, nothing to sign up for. Every screenshot below is the
app running on a phone, not a mockup.

<p align="center">
  <img src="docs/screenshots/onboarding-identity.png" width="260" alt="Step 1 of 6: create your identity — a keypair on this phone">
  &nbsp;
  <img src="docs/screenshots/onboarding-trust.png" width="260" alt="Step 5 of 6: how strangers trust each other here">
  &nbsp;
  <img src="docs/screenshots/onboarding-backup.png" width="260" alt="Step 6 of 6: back it up now, with one encrypted file">
</p>

Your identity is a keypair made on the phone — no email, no phone number, nobody
to register with, *which is also why nobody can restore it for you*. The app
says that out loud rather than burying it. The second step asks what people
should call you and whether contacts may pay you directly, and states the
linkability cost of saying yes right there. The last step is the backup,
because a wallet you cannot restore is the one way a person actually loses
money here. Walked from a wiped phone on 2026-09-06: setup, first card, first
chat, first funds, first payment and first listing, about twenty minutes end
to end, most of it waiting for the chain.

## Money that is yours

<p align="center">
  <img src="docs/screenshots/home.png" width="260" alt="Home: balance in XMR and USD, synced, a warning that the wallet is low on notes">
  &nbsp;
  <img src="docs/screenshots/pay.png" width="260" alt="Paying: amount, fiat, fee breakdown, what is left after, speed">
  &nbsp;
  <img src="docs/screenshots/activity.png" width="260" alt="Activity: a statement with counterparty, receipts and running balance">
</p>

A self-custodial Monero wallet with fiat conversion throughout. Paying shows the
whole arithmetic before you commit — amount, the estimated network fee, the
total, **what you have left afterwards**, how many notes it spends and roughly
how long it will take — and lets you pick a speed. The history is rebuilt from
the chain: sends identified by key image, change never shown as income, every
row carrying the running balance so the statement and the balance screen can be
checked against each other.

Monero spends discrete notes rather than a balance, so a wallet holding one big
note can be unable to pay twice in a row. That is the red banner on the left:
the app counts the notes it can spend and tells you to break one **before** you
are standing at a counter, rather than failing there.

## People, and conversations that carry money

<p align="center">
  <img src="docs/screenshots/card.png" width="260" alt="Share your card: good for one person, QR, copy link, expires in 24 hours">
  &nbsp;
  <img src="docs/screenshots/chat-tab.png" width="260" alt="A café conversation: itemised bill marked paid, the payment, the receipt">
</p>

A contact is a keypair, not an identifier. You hand someone a card — by QR,
`ducat:` link, or an **NFC tap** — and it is *good for one person*: once claimed
it stops working, so a screenshot that ends up somewhere else is not a way in.
One scan opens a mailbox-based conversation that works while either side is
offline.

Those conversations carry commerce, not just text: itemised bills whose lines
**must** sum to their total or the message is refused, payments, and receipts
issued by the payee pointing at the transaction they acknowledge. Replies,
reactions and unsend work the way you expect; a search box finds what anyone
said — receipts included, since a bill's items live in its body. A **group**
is a roster that only grows, carried over the pairwise threads, and its words
ride **one shared board record per generation** (§16.24): every member writes
its own pages under a group key the roster carries, so a message to five people
is one write instead of five, and the record cannot be told apart from any other
by the network. Nobody can forge as anyone else, leaving is local, and the app
states the shape plainly before your first one. A group can **split a bill**: one total becomes a pairwise request
to each person and a sentence in the group everyone can check the arithmetic
against, and each request flips Paid ✓ as its §16.14 reference lands. A
standing rent or dues becomes a **recurring bill** — the *asking* repeats on a
schedule; every payment is still approved by hand, because a request carries
no authority.

<p align="center">
  <img src="images/group-board.png" width="260" alt="A group on a board: replies and reactions, one shared record per generation, nobody to forge as">
  &nbsp;
  <img src="images/chat-search.png" width="260" alt="Searching what people said: name hits first, then messages — receipts included">
</p> Encryption is
X3DH-shaped with one-time prekeys and forward secrecy — and when the app has to
fall back to the signed prekey it shows you an open lock rather than hiding it.

## A ride, with nobody dispatching it

<p align="center">
  <img src="docs/screenshots/hail.png" width="300" alt="Hail a ride: route on a map, distance, time, price, and what a rideshare would charge">
</p>

Type where you are going. Your phone turns a GPS fix into a geocell — a public
bulletin board *whose address is the place itself* — and posts a hail: a
claim-once card, a coarse area, and an offer priced from the real driving route.
Drivers watch their cell and its neighbours and claim it; the DHT referees the
race, and no matchmaker exists.

**The board learns almost nothing.** A bulletin board is read by everyone
reading that board, so a hail publishes only what a stranger needs in order to
*decide*: two ~1.2 km cells, a fare, and a persona whose burn and receipts a
driver can weigh. **No name at all** — not on the card, not in the record
behind it. Your name, your picture and the actual doorway you are standing at
go to the one driver who claims, sealed in the thread that claim opens.

The green line is the point. DUCAT's rates sit about 15% under a rideshare's
rider-side rates — on this short trip its fare floor puts it further under still,
$6.00 against about $9 — **and the driver keeps all of it**, where a rideshare
would have paid them roughly 71% of what the rider handed over. Pricing inside
that gap is what lets the rider pay less *and* the driver earn more at the same
time; it is the absent platform cut, handed to both of them. Acceptance arrives
with a face on it: name, car, colour, plate, ETA — and, when the driver has set
them, a small picture of the car and of the driver. Those ride the driver's half
of the card's inbox, **sealed to the rider** rather than signed in the open, so
the curb full of strangers reading the same board learns none of it either.

One trade, stated plainly on the screen: address search, routing and map tiles
query OpenStreetMap's servers — the single place DUCAT sends location
off-device. The boards themselves never carry better than ~1.2 km.

## Your phone is the whole business

<p align="center">
  <img src="docs/screenshots/modes.png" width="260" alt="Operating modes: personal, point of sale, bar tab, taxi, donations, marketplace, renting, hire help, kiosk">
  &nbsp;
  <img src="docs/screenshots/pos.png" width="260" alt="Point of sale: two items rung up, running total in XMR and USD">
  &nbsp;
  <img src="docs/screenshots/pos-code.png" width="260" alt="One code to scan; the itemised bill arrives on the customer's phone">
</p>

Pick a mode and the entire app hands over — its own tabs, nothing of the
wallet's. A **point of sale** rings up items or takes a typed total and shows
one code; the bill arrives on the customer's phone the moment they scan it, and
a receipt goes back when they pay. A **bar tab** pings every drink to the
customer and closes with one bill they can settle from the bus home. A
**kiosk** faces the other way — customers tap what they want on a screen that
belongs to them for a minute, staff live behind a PIN — and a **donation box**
offers both rails: a DUCAT code that opens a conversation and sends the donor
a receipt once the money arrives — tax paperwork, filed under Donations in
their statement — and a standing address any Monero wallet can give to, with
its linkability cost stated on screen. A shop's sales-tax rate is one number in settings; the till,
the tab and the kiosk compute the line and the receipts carry it, because a
business using this has books to keep. **Marketplace** and **hire help** put
things and hours on the same boards the rentals use — list once, found by
whoever is nearby, settled through the same stakes.

<p align="center">
  <img src="images/bar-tab.png" width="260" alt="Bar tabs: open tabs, billed and waiting, one bill at close">
  &nbsp;
  <img src="images/kiosk.png" width="260" alt="Kiosk mode, customer side: tap what you want, tax shown before you commit">
  &nbsp;
  <img src="images/donations.png" width="260" alt="A standing donation code, its linkability cost stated on screen">
</p>

<p align="center">
  <img src="docs/screenshots/taxi.png" width="300" alt="Taxi mode: watch a stand, choose how wide an area, fares and meter tabs">
  &nbsp;
  <img src="images/taxi-meter.png" width="300" alt="The meter: rate typed once, a pickup code, terms land in the chat when it starts">
</p>

**Taxi** mode is a driver's whole day: choose how wide an area to watch, take a
hail, run the meter, and see today's take. The meter is deliberately
per-minute, not per-mile — elapsed time is the one figure both people in the
car can verify, and the bill's line item carries the arithmetic ("6 min 02 s ×
$0.27/min") so the rider can check it against the rate that landed in the chat
before the wheels moved. Distance-priced rides are the hail's job, where the
route is quoted and agreed before anyone commits. Almost none of this needed a
new wire object — the spec's proudest sentence.

## Renting out a room or a car

<p align="center">
  <img src="docs/screenshots/renting-form.png" width="260" alt="Listing a vehicle: the public half that goes on the board">
  &nbsp;
  <img src="docs/screenshots/renting-private.png" width="260" alt="Only for whoever books it: the address and handover details never go on the board">
  &nbsp;
  <img src="docs/screenshots/rent-search.png" width="260" alt="Finding a car nearby: price, stake, specs and a way to ask">
</p>

Listings work like hails, on coarser boards — about five kilometres across,
because people will travel to collect a set of keys. The form is split in two
and the app tells you which half is which: everything in the first part **goes
on a public board that anyone nearby can read**, and the address, where the keys
are, and the plate go in the second, which never leaves your phone until a
booking is real.

Searching reads your board and the ring around it, showing what it finds as each
board answers. What comes back is enough to decide on — make, model, year,
gearbox, fuel, price and the stake — plus a card to open a conversation with.

<p align="center">
  <img src="images/marketplace.png" width="260" alt="Marketplace: a record player found on the board, price and stakes, Ask about it">
  &nbsp;
  <img src="images/hire-help.png" width="260" alt="Hire help: a bike tune-up found nearby, priced per hour">
</p>

The same boards carry **things for sale** and **somebody's time** — a record
player and a bike repair are found the way a car is, asked about the same way,
and settled through the same stakes. A notice carries a thumbnail; opening a
listing fetches its **bundle** from the seller's own phone — a description of
up to 8 000 characters, up to 24 photographs at full size, a small table of
specs, and attached files — with the seller's own figure ("USD 8") shown beside
what that is worth at today's rate. The bundle is a directory with a
`listing.json` at its root (§16.18.3), refused whole on any key it does not
name, so a bad document cannot hide good pictures.

<p align="center">
  <img src="images/marketplace-listing.png" width="260" alt="A listing opened: its pictures, the seller's description, the price they typed and today's conversion">
  &nbsp;
  <img src="images/marketplace-worldwide.png" width="260" alt="Worldwide: publications on topic boards, every shelf at once">
</p>

Publications — a newspaper, a serial, a piece of software — are sold
**worldwide** on topic boards rather than by neighbourhood: a post lands on the
topic's board and on its language's board both, and "Everything" reads all six
shelves side by side. A cover rides the notice the way a thumbnail rides a
listing.

## Why a stranger can trust you

There is no company in the middle to take sides, so DUCAT does something
simpler: **you both put up a stake, and finishing gives it back.**

Each side stakes a share of the price — about **10% on a ride, 20% on a place to
stay, 30% on a vehicle**, because the more an asset can be damaged beyond its
rental price, the more each side puts down. Finish and both stakes come home;
the fare goes to the driver. Nobody can take a stake, including us: the money
sits in an address only the two of them can open, and the release hands each
side their own back by name. The phone explains this before your first deal —
it is the fourth screen you ever see.

Those numbers are argued rather than guessed. Bisq is the closest working
precedent — 2-of-2 with no custodian, deposits from both sides, a 15% floor and
a 50% ceiling, chosen expressly so cooperation is likely *without* a published
reputation system — a privacy cost DUCAT declines too, which is why the
reputation it does have (below) is weighed by the reader and published nowhere.
The dual-deposit literature proves the arrangement cheat-proof at equilibrium
but derives no optimum, so the ceiling comes from practice, where large deposits
are known to price people out.
Two bounds fall out: a stake worth less than the fee to return it becomes zero
rather than decoration, and none exceeds half the price. The exposed side funds
second — the payer carries the price *and* a stake, so their money never sits
alone in a shared address.

When a deal wants more than that, **escrow with no company behind it (§17.9)**:
rider, driver and a mutually trusted arbiter contact run a distributed key
generation over the sealed thread — three devices derive one Monero address,
each holding only a share, any two able to sign, no dealer anywhere. The happy
path is two taps. Anything else is a settlement — either side proposes a split,
the other signs or counters. A stranded party asks the arbiter, whose
co-signature *is* the ruling; a captured arbiter can at worst pick between the
named parties, never pay itself. Chain-proven on stagenet in every shape,
including a two-input FROST release.

And when there is no deal yet — a listing from a name you have never seen, a
till you are about to pay — the question is what that name *cost*. DUCAT's
answer is a **burn (§9.5)**: a persona may destroy XMR by sending it to an
address nobody holds the keys to, derived from a hash anyone can recompute, and
carry Monero's own payment proof for it, bound to that persona by name. The
proof travels as a link in a thread; the other side's client checks it against
its own node for exactly the proven amount and asks a second node whether the
transaction is in a block, and from then on the persona wears it in words
wherever a decision is made — *burned 0.01 XMR, since block N* — never as a
score. The gate is the rule that matters: the client warns whenever what you are
about to put at risk exceeds what the other side has burned, because a name that
cost nothing has nothing to lose by vanishing. A seller can ask the other way
round — a listing may name **the least a buyer's persona must have burned**, and
a buyer whose own burn falls short is told before they commit rather than after
they are ignored.

After a settled deal either side may sign a **rated receipt (§9.2)** to the
other — one to five, one sentence — and a persona shows its record on request;
every reader weighs those receipts itself, one voice per signer, counting only
signers whose own burn it has verified, so a record is envelopes, never a number
somebody else computed. And where money has never changed hands there is the
oldest signal of all: **I know them.** Anybody you have met in person can sign a
vouch for your persona, and a reader counts only the vouches signed by people
*already in their own contacts* — "Pat and Sam know them", one hop, never a
score, never a graph anybody walks. Nothing about any of this is published
anywhere: every piece of it travels in a sealed thread, weighed by the one
person reading it.

## And a stolen phone is not a wallet

An unlocked phone in somebody else's hand is a bearer instrument — that is the
question "you see exactly what you sign" never asks. DUCAT asks it the way the
payment app already on your phone does, because that is the shape people
already know: **unlock the phone, open the app, tap.** A device you unlocked in
the last two minutes carries a payment; there is deliberately no tier below
that, because what leaves is money nobody can reverse, not a transit fare.

Above one number you set — a hundred of whatever you price in, by default — the
app asks for its own PIN, **every time**, not once per window. That difference
is the whole point: somebody who reads a PIN over your shoulder and then takes
the phone gets one large payment out of it rather than as many as they can tap.
A rolling hour counts too, because a per-payment limit alone never stopped
twenty payments just under it. A phone with no lock screen establishes nothing
and asks for the PIN on all of it.

None of this touches the wire (§15.5.1). The person you are paying never learns
which rung you cleared and cannot ask for an easier one — a counterparty able
to influence verification would always ask for the weakest, which is a
downgrade attack the card networks spent years patching out.

## It tells you what things cost you

<p align="center">
  <img src="docs/screenshots/profile-privacy.png" width="300" alt="Profile: the linkability cost of letting contacts pay you directly, stated in orange">
</p>

Convenience has a price in a privacy system, and the app names it at the moment
you choose rather than in a policy nobody reads. Letting contacts pay you
directly means reusing one address — so it says that anyone watching the chain
can tell the same person was paid each time, *including people who only ever paid
you once*, and points at the alternative. The same habit runs through the app:
a mempool sighting is shown as *seen, never settled*; a profile is always
presented as the **claim** it is; a donation address states its linkability cost
on screen.

## And it behaves like an app

Notifications that hide amounts from the lock screen and deep-link into the
thread they announce, unread badges, an encrypted backup that carries the
*people* (contacts, outbox keys, prekeys, chain counters) as well as the money,
a staleness nudge when contacts outgrow the last export, redacted
crash-surviving logs, and a torch on the scanner — because codes get scanned
across dark bars. It speaks twenty languages — every screen reads from
resources, plurals are composed rather than concatenated, and Arabic and Farsi
prove the mirror. A dark theme, because bars are dark.

<p align="center">
  <img src="images/home-arabic.png" width="260" alt="Home in Arabic: full right-to-left mirror, Eastern Arabic numerals">
  &nbsp;
  <img src="images/chat-dark.png" width="260" alt="A money-carrying conversation in the Mocha dark theme">
</p>

Receipts are records, not messages: every receipt lives in its own store,
survives thread and contact deletion, and rides the backup. The memo travels in
the sealed notice — never on the chain, because a public memo is a note stapled
to a banknote.

A long action says which stage it is in — "putting the pictures on the swarm",
"issuing the card", "writing to the board" — and an error arrives as a
sentence. Every list says why it is empty: not connected, still looking,
nothing here, or a read that failed, four different sentences with four
different ways out. Faces are rounded rectangles on both clients, a profile
can carry a picture and a car can carry one too, and the Status page shows the
node's routing table — how many of the nodes it knows still answer — with a
**Reconnect** that stops and starts the node with its table purged, which is
what a person does by hand when the network has been slow for an hour. Both
clients do it themselves when the node has sat unattached for three minutes.

<p align="center">
  <img src="images/status.png" width="260" alt="Status: node attached, peers, the routing table's live and dead counts, Reconnect">
</p>

## The same application on a desk

<p align="center">
  <img src="images/desk-chat.png" width="420" alt="The desk's Chat page: groups on boards above the pairwise threads, a conversation pane">
  &nbsp;
  <img src="images/desk-market.png" width="420" alt="The desk's Market page: listings near a cell with their thumbnails">
</p>

<p align="center">
  <img src="images/desk-kiosk.png" width="420" alt="The desk as a kiosk: an order with a code any Monero wallet can pay, and a card a DUCAT customer answers instead">
  &nbsp;
  <img src="images/desk-status.png" width="420" alt="The desk's Status page: the node, its routing table, Reconnect, the log">
</p>

The desktop client is a native window over the same Rust the phone runs —
`app/` holds the logic, `applications/desk/` the window — so a shopkeeper's
till, a kiosk, the library's press room, the market and the feed are one
implementation on every screen. It speaks the phone's twenty languages from
the same resources. It carries the trust surface too — burning, checking
somebody's proof, rating them after a deal, vouching for them, and a listing's
minimum. Proven against the phone across every rite: chat, groups on boards,
bills and receipts, a kiosk order paid from a phone that had never met the
desk, files and sites served and fetched, calls with real sound.

## The repository

```
ducat-protocol.md   the spec — 1.1.0-dev13 on this branch (1.0.0-rc1 is the frozen line), changelog first
core/               reference implementation (Rust)
vectors/            442 conformance cases + schema — the published artifact
conformance/        four checkers: schema, second implementation, spec audit,
                    declared dependencies
harness/            end-to-end over real Veilid routes and real settlement
sim/                offline simulator and market scenarios
app/                ducat-app: the application logic in Rust — identity,
                    contacts and the mailbox, wallet, till, library, groups,
                    boards, ledger, backup — ported from the phone, tested,
                    shared by every client that is not a JVM
applications/       every client: android/ (Kotlin/Compose over a UniFFI
                    bridge); desk/, the desktop client — a Tauri window over
                    ducat-app for Linux/Windows/macOS; and desktop/, the
                    earlier Compose desk, which compiled the phone's sources
                    against a shim and still runs the field-day tasks.
                    iOS gets a folder when it earns one.
mobile/             the Rust bridge: wallet, scanner, mailbox, node; vendor/
                    holds the crates carried with a change of ours (see each
                    NOTICE), veilid-core among them
research/           one-off measurements: Veilid throughput, Monero multisig,
                    FROSTLASS, wallet-layer probes. Evidence, not product.
```

## Checking it

```sh
python3 -m pip install -r conformance/requirements.txt   # once
cargo test --workspace                      # core, sim, harness
python3 conformance/validate_vectors.py     # every vector against schema.json
python3 conformance/ducat_check.py          # a second implementation runs them
python3 conformance/audit_spec.py           # the document against the code
python3 conformance/check_requirements.py   # nothing imported goes undeclared
```

All of it runs on every push (`.github/workflows/checks.yml`), together with
both clients' builds and a render of every desk screen.

The last one exists because prose drifts from code silently — a stale sentence
throws no exception. It has caught a normative section that was referenced three
times and never written, a field range the registry did not declare, and six
vector kinds the document never named.

## On the shoulders it stands on

DUCAT rides [Veilid](https://veilid.com), a network built by people who
explicitly refused to monetize one, and treats that as a **dependency, not a
coincidence** — the spec's stewardship section (§18.7) makes it normative: no
protocol fees, no node payment, ever; every client a full participant; records
minted for live purposes and forgotten when spent. The delivery model follows
[VeilidChat](https://veilid.com)'s published corrections rather than repeating
its mistakes, and says so in the changelog. Settlement is
[Monero](https://www.getmonero.org), scanned and spent by an embedded
[monero-oxide](https://github.com/monero-oxide/monero-oxide) wallet — no
`wallet-rpc` daemon on the phone.

## What is proven, and what is not

Demonstrated end to end on stagenet, over live private routes: `direct`, `fast/1`
and escrow settlement; card exchange and claim in both directions (as URIs —
never yet over NFC); ten attacks refused; the abandonment paths that leave a
single-sided receipt; the bar-tab flow phone-to-desktop, bill to receipt; and
two complete dispatched rides phone↔desktop — geocell hail to on-chain
settlement with tip and receipt, the second without a single lost message.
And the escrow arc: two phones and a desk arbiter built a 2-of-3 over the
mailbox and independently derived one address; a bonded hail ran fund →
fare-secured-by-own-scan → consent release → broadcast, driver paid. Every
release shape is a distinct transaction verified on-chain through the one
shipping engine: the plain sweep, the split, the arbiter ruling signed with
the funder absent, and a reservation's two-input release spending both
parties' stakes at once. Renting was proven the same way: two unrelated desks,
one posting and one searching, converging on a board addressed by the
neighbourhood — including the overflow ladder, where thirteen cars spread
across two shards of a full board and a stranger found every one of them. And
then from a phone: a handset that had never heard of the seller opened Rent a
car, had the listing on screen in under six seconds, tapped Ask about it, and
had claimed the card and delivered its question 1.2 s later. The bonded ride
has now been driven to the end on two phones as well — the driver proposing
the split, the rider signing it on the screen that asks, the bond broadcast
and both stakes home. And a **booking**, which had never been driven at all:
two clients, one card, one escrow address each side derived independently,
the owner accepting by funding their own deposit (0.000600), the guest paying
rent and theirs (0.002600), the pot confirmed at 0.003200 by the guest's own
scan rather than anyone's word, and — after the outputs matured — the owner
proposing the split, the guest signing it, the release broadcast, both sides
whole. It resumed the escrow rather than starting a second one when a Monero
node timed out mid-run, which is the behaviour a phone that loses signal
halfway through a booking needs.

Not proven, and stated here rather than buried: **no external adversarial
review** (§2.5 is the project's own argument for why that matters — an
*internal* five-surface pass ran on 2026-09-07 and most of what it found is
fixed, which is a different and lesser thing: a review by the people who wrote
it tells you what they thought to look at), no implementer who has never read
`core/` (O21), NFC compile-verified but never field-tested between two phones,
and no measurement of the tap on a handset. The desk has **no second factor at
all** — no device credential and no secret of its own — so the spend gate above
runs on the phone and cannot run there.
The latency figures in §8.7.2 are a desktop with an attached node. The
booking arc above ran between two headless clients; **its screens have since
carried one** — on 2026-08-25 two emulators on the live network and live
stagenet ran a marketplace sale (`284eb311`) and a two-day gear hire
(`709f4d38`) entirely through the UI, and a hail was driven rider-to-driver
the same way, hail to release (`112e0983`). What that does not answer is a
handset: two radios, two batteries, two independent clocks. The settlement
UI's counter-offer ran for the first time on 2026-08-25 (`74bc40b9`), and a
counter to a counter the same day — four proposals deep, settled at the
countered figure (`ba8f17f6`). **Backup and restore ran the whole way on
2026-08-26** — export, wipe, restore, and the phone came back with its
persona, contacts, threads, shop and till, then sent and received again —
which leaves only the OEM file picker as the untested part. **Live
position (§15.12) ran the same day** (`3382f6e3`): offered after the
accept and nowhere else, read, rendered, aged into "last seen N seconds
ago" when the sender left the screen, released when the sender stopped,
and swept off both phones by the poller when the ride settled — with the
one thing an emulator cannot judge, a dot that actually moves, left to
the field day, because `adb emu geo fix` reports OK and changes nothing. A co-signer used to consent
to a stated fee and not an itemised destination list; since 2026-09-14 the
proposal is read back out of the transaction's own re-encoding, so the
destinations, the inputs total and the fee are all on the screen, and a
client refuses a proposal it cannot describe. **On 2026-08-27/28
every escrow rail ran end-to-end through the UI in one day** — a marketplace
sale (release `f38e2f89`, the listing selling out and taking itself down), a
street hail driven rider-to-driver with the live position stream crossing
phones (`2b6e2252`), a two-day gear rental with the deposits coming home
beside the rent (`f2638fdf`), and a hire-help job (`446aa13f`) whose first run
surfaced and fixed a real race: a co-signature crossing a re-proposed release
round now heals automatically instead of stranding the deal. The same sweep
walked the metered taxi day — claim-once pickup code, terms into the chat at
start, the per-minute bill checked to the cent — after the meter itself was
caught deriving money from the wall clock and moved to the one that only runs
forward.

**2026-09-06.** A phone wiped to nothing was walked through setup, its first
card, first chat, first funds, first payment, first listing, a kiosk sale paid
end to end with the receipt back in three minutes, and then wiped again and
restored from its own backup — contacts, threads, wallet and listing all
back, the listing re-posted by the next sweep without the photographs the
backup does not carry. Groups moved from fan-out to shared boards the same
week and were proven desk↔phone, including two groups of the same people and
a member leaving. The same day the network cost was measured with veilid's own
counters rather than guessed: a phone holding an address book and ten listings
was moving 300 KB/s all day, because every poll re-opened its records and
veilid re-publishes a record on every open, because every contact and card was
watched, and because each seeded listing re-resolved every peer every five
minutes. Opening once, watching only threads that spoke within a day, and
advertising over the route already held cut it by a quarter to a third; what
remains is mostly the node's own upkeep and the seeds, and the phone now logs
its own figures every five minutes so the next cut can be measured too.

A driver's watches did not work for the whole life of the feature, which is
worth stating plainly because it was invisible: arming one requires the DHT
record to be open in this process, a board is never open, so the network
refused every watch with "record not open" and the return value was
discarded. Every fare any driver ever saw was found by the sweep, a lap late.
It is fixed and measured (`:desktop:watchtest`): a notice posted to a watched
board rings the watcher 10.7 s after the write lands, and the ring now names
which board changed, so a driver reads that one instead of all eighteen.
Searching a quiet neighbourhood is bounded, and the screen says so while it
happens. Measured against the live network from a node with nothing else to
do: a board somebody has posted to answers in 1.1 s, and an empty one takes
21.0 s — flat, to the millisecond, across eight different empty boards,
because that number is the DHT giving up rather than searching. A search
reads your own cell first and then the ring of eight around it, drawing each
as it lands, so a car parked near you is on screen in under six seconds while
"nothing listed around here" takes about forty and counts the areas off as it
goes.

**2026-09-14/15 — the trust layer, walked rather than argued.** A desk burned
0.01 XMR to the unspendable address, made Monero's own payment proof at send
time, signed the `BURN_PROOF` once the block landed, and showed it as a link;
a second desk that had never met it opened the link, checked the proof against
its own node for exactly the proven amount, got the block from a *different*
node, and wore the result in words — 12 seconds from proof to verdict. The same
walk on a handset, including a wipe and a restore that brought the envelope back
byte for byte. A rated receipt travelled desk to desk in 47 s and was weighed
correctly at zero, because the reader had verified no burn of the signer's.
Four desks proved the vouch rule: two people who had met a stranger each signed
one, and a reader holding both of them as contacts — and the stranger as
nobody — concluded "2 of your contacts know this person" 18 s after asking. A
marketplace walk paid through the gate with the warning standing, on-chain.

**2026-09-15 — a hail that says where, not who.** The rider's name used to go
out twice, on the card and in the record behind it, because a card's own half
is written before there is anybody to seal it to. It goes nowhere now. Walked
desk to desk: a nameless card claimed, the driver's contact reading *unnamed*,
then the introduction naming the rider, then the doorway — 52 seconds from
claim to a driver who knew who and where. The two-phone version is still owed,
and is on the field-day list.

## Community

Questions and ideas are welcome in this project's thread in [The Abyss](https://discord.gg/TGh8Ww2acj), my Discord server for cybersecurity, geopolitics, elections and privacy.

## License

[BSD-3-Clause](LICENSE) — the same license as Monero. Note that §18.7's
obligations (no carriage fees, full participation) are conformance
requirements of the *protocol*, not terms of the license: build anything you
like from this code, but a client that monetizes carriage is not DUCAT.
