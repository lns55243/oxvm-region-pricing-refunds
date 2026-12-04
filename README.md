# oxvm review: what oxvm.io actually sells, why the same server costs $3.39 in one region and $6.69 in another, and how the refund policy works

oxvm.io sells cloud servers (VPS) in 16 cities, starting at **$3.39 a month** in Hong Kong, Tokyo, Singapore, Washington, London and Ho Chi Minh City, and **$6.69** in Frankfurt and São Paulo. You sign in with a code sent to your email, pay, and the server is normally online a minute or two later with its IP address, username and password shown on the order page. That is the product.

Before any of that matters, there is a naming problem to clear up, because "oxvm review" in a search box returns at least five unrelated things. If you land on the wrong one you will end up reading about a $79 Mac app or an enterprise benchmark machine and wondering why the pricing makes no sense.

> **Short version:** oxvm.io suits a small server in a specific city that you set up once and leave alone. Choose the city first, because you cannot move a server between regions later, and check the refund window before you pay, because money comes back as account credit, not to your card. 👉 [See the current oxvm.io plans and invite price](https://oxvm.io/i/QG69BML9)

## Which "oxvm" did you actually search for?

Five different products use this name or something close to it, and only one of them is a VPS host.

| Name you may have found | What it actually is |
| --- | --- |
| oxvm.io | Cloud servers (VPS) in 16 cities, from $3.39/mo. This is what the rest of this review covers |
| Oxid VM | A $79 one-time Mac app that runs Linux, Windows 11 on ARM and macOS virtual machines on Apple Silicon, with Docker and single-node k3s bundled |
| OxVM (browser runtime) | A developer tool for running Linux x86-64 software inside a browser tab, aimed at embedded demos and labs |
| Oxide OxVM | A cloud virtual machine from Oxide Computer, used in STAC-M3 financial time-series benchmarks at 128 vCPU and 1.25 TiB of RAM |
| Oracle VM | Oracle's enterprise virtualization platform, usually shortened to OVM |
| VoxVM | A separate VPS and game-server seller with its own review history |

Search results mix all of these together, which is why so many "oxvm reviews" describe features the VPS host does not have. The $79 figure belongs to the Mac app. The 128 vCPU benchmark machine belongs to Oxide. Neither has anything to do with a $3.39 server in Tokyo.

## Every region oxvm.io lists, and what each one costs

These are entry prices: the smallest configuration available in each city, billed monthly.

| City | From, per month | Order |
| --- | --- | --- |
| Hong Kong | $3.39 | [Hong Kong plans](https://oxvm.io/i/QG69BML9) |
| Tokyo | $3.39 | [Tokyo plans](https://oxvm.io/i/QG69BML9) |
| Singapore | $3.39 | [Singapore plans](https://oxvm.io/i/QG69BML9) |
| Seoul | $4.69 | [Seoul plans](https://oxvm.io/i/QG69BML9) |
| Taipei | $4.69 | [Taipei plans](https://oxvm.io/i/QG69BML9) |
| Ho Chi Minh City | $3.39 | [Ho Chi Minh City plans](https://oxvm.io/i/QG69BML9) |
| Bangkok | $4.69 | [Bangkok plans](https://oxvm.io/i/QG69BML9) |
| Jakarta | $4.69 | [Jakarta plans](https://oxvm.io/i/QG69BML9) |
| Manila | $4.69 | [Manila plans](https://oxvm.io/i/QG69BML9) |
| Mumbai | $4.69 | [Mumbai plans](https://oxvm.io/i/QG69BML9) |
| Dubai | $4.69 | [Dubai plans](https://oxvm.io/i/QG69BML9) |
| London | $3.39 | [London plans](https://oxvm.io/i/QG69BML9) |
| Frankfurt | $6.69 | [Frankfurt plans](https://oxvm.io/i/QG69BML9) |
| Washington | $3.39 | [Washington plans](https://oxvm.io/i/QG69BML9) |
| Los Angeles | $4.39 | [Los Angeles plans](https://oxvm.io/i/QG69BML9) |
| São Paulo | $6.69 | [São Paulo plans](https://oxvm.io/i/QG69BML9) |

Frankfurt is the city with the most detail published: 13 plan sizes, topping out at 4 vCPU and 8 GB of memory, all with an NVMe system disk. Every city uses the same configurator, where you set CPU, memory, system disk, bandwidth and monthly traffic, then pick a term and an operating system before the price is shown.

## The city matters more than the plan size

The spread between the cheapest and the most expensive city is $3.39 to $6.69, roughly double, for the same brand and the same control panel. Anyone in Europe should notice that London starts at $3.39 while Frankfurt starts at $6.69. If your users are in Germany, Frankfurt is the lower-latency choice and you pay for it. If they are spread across Europe, London costs half as much and is still a short hop from most of the continent.

São Paulo at $6.69 is the other premium location, which is normal for South America. Everything in Asia except Seoul, Taipei, Bangkok, Jakarta, Manila and Mumbai sits at $3.39.

Pick the city by where your traffic comes from, then pick the smallest size that fits. A rebuild in a different city means buying a new server and migrating, so the city decision is the one that sticks.

## What you configure, and the ceiling to plan around

At order time you choose CPU, memory, system disk, bandwidth and monthly traffic, plus the billing term and the OS. Nothing in the published specs suggests burst or shared-core trickery, but treat 4 vCPU and 8 GB as the realistic ceiling for now: it covers a small web app, a database that fits in memory, a VPN endpoint, a build runner or a game server for a handful of players. It does not cover anything that needs a GPU or a lot of RAM per core.

The system disk is NVMe, which is the part that matters for database and container workloads.

## The refund rules are the part to read twice

oxvm.io lets you delete a server at any time and refunds it automatically, but where the money goes and how much of it comes back depends on when you delete.

- **Deleted within 3 days of purchase:** refunded by the day, so you pay only for the days the server existed.
- **Deleted after 3 days:** the month in progress is not refunded, and whole months that have not started are refunded in full.
- **Where it goes:** account credit, not back to your card.
- **The handling fee** charged on online payments is not refunded.

Two practical consequences. First, the 3-day window is the real trial. If you are testing whether a city gives you acceptable latency, run the test and delete inside 72 hours. Second, a long prepaid term is only refundable in whole unstarted months, so a 12-month purchase you cancel in month two returns ten months of credit to the account, not cash.

That is a fairer policy than a strict no-refund host, but it is credit, and credit is only worth what you plan to spend with the same company. 👉 [Start with a monthly server and test it first](https://oxvm.io/i/QG69BML9)

## Two settings you cannot change after deployment

The operating system can be reinstalled or swapped at any time from the control panel. The region and the size cannot be changed.

That single limitation should shape how you order. If there is a real chance you will need 8 GB instead of 4 GB in three months, either buy the larger size now or accept that upgrading means standing up a second server and moving your data across. The same applies to the city: a server in Singapore stays in Singapore.

## Account, payment and the fee nobody mentions

Sign-in works with a code sent to your email. There is no password to set and no identity verification, which is unusual for this price bracket and useful if you object to uploading documents for a $3.39 server.

Payment options are card, Alipay, Apple Pay, Google Pay and USDT. Online payments carry a handling fee; USDT does not. The handling fee is not refunded if you later delete the server, so factor it into the first order rather than being surprised by a total that is a little above the advertised monthly price. 👉 [Check the total at checkout before paying](https://oxvm.io/i/QG69BML9)

The invite link this review points to carries code **QG69BML9**, described as 10% off a first order. Enter it in the promo field at checkout and confirm the discounted total on the payment screen. I could not find a public page stating the code's terms, expiry or which plans it applies to, so treat the 10% as something to verify at the payment step rather than a promise.

## Who should not buy this

**You need to resize without rebuilding.** Size is fixed at creation. If your workload grows in steps, a host that lets you scale up in place will cost more per month and save you a migration.

**You need a contractual uptime guarantee.** The pages I checked do not publish an SLA or a managed-support tier. For a personal project that is fine; for anything with a customer-facing promise attached, ask support directly before paying.

**You need Windows licensing included.** Nothing published says a Windows licence is bundled, and at these prices it would be surprising if one were.

**You need GPUs, big memory or multi-node anything.** 4 vCPU and 8 GB is the top of the range.

**You want a managed platform.** This is an unmanaged VPS: you get an IP, a username and a password, and the rest is yours to configure.

## How to order without wasting the first three days

1. Choose the city nearest your users, not the cheapest one, unless the two happen to be the same.
2. Pick the size you expect to need in three months, since you cannot grow into it later.
3. Sign in with the emailed code, then pay. Use USDT if you want to skip the handling fee.
4. Apply **QG69BML9** and check the discounted total before confirming.
5. The IP, username and password appear on the order page and arrive by email, usually within a minute or two.
6. Run your latency and disk tests immediately. If the server disappoints, delete it inside 72 hours for a per-day refund.

Someone who wants one small server in a specific city, configured once and left running, gets a straightforward deal here: $3.39 to $4.69 in most regions, no identity check, and online in a couple of minutes. Anyone who expects to resize, relocate or cancel for cash back is buying the wrong shape of product.

👉 [Pick your region and see the current oxvm.io price](https://oxvm.io/i/QG69BML9)
