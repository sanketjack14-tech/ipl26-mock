# IPL mock auction – Goa (2027 season mini-auction)

A multiplayer mock IPL auction. Nobody needs an account.

- **Auctioneer:** open the site on a laptop or TV. You get a room code, a link and a QR code.
- **Team owners:** each franchise has its own invite code, for example `G335EF-7KQ2`. In *Users & setup → Team invite codes* you copy a team's link or show its QR code, and send it only to that team's owner. They open it on their phone, type their name, and can then bid for that team only. If a code reaches the wrong person, press **New code**: the old code stops working and anyone who joined with it is removed.
- **Watchers:** the plain room link lets anyone follow the auction live, but they can't bid.

## Data
- **Auction pool:** the official BCCI list of 282 players (3 Dec 2026), with set numbers, set codes and base prices, in lot order. Three extra players were added on request as set 40: Rahmanullah Gurbaz, Devon Conway and Mayank Agarwal.
- **Teams:** each franchise's retained and traded-in players with prices, purse left, squad size and overseas count, all from the official IPL auction page. The *Teams* tab shows one squad table per team. Players bought in the auction are added at the top, highlighted.

## Rules built in
- Purses and open slots for the 10 franchises as reported after retentions (₹295.60 Cr, 66 slots, 25 overseas). You can edit them in *Users & setup*.
- Squads must have 18 to 25 players, with at most 8 overseas.
- The opening bid is the base price. Raises are ₹5 L up to ₹1 Cr, ₹10 L from ₹1–2 Cr, ₹20 L from ₹2–5 Cr, and ₹25 L above ₹5 Cr.
- Mini-auctions have no right-to-match.
- The overseas fee cap is ₹18 Cr. The player is paid the cap, the team pays the full bid, and the excess goes to BCCI welfare.
- A player is sold 30 seconds after the last bid, or goes unsold if nobody bids.
- An optional check keeps ₹30 L for every slot a team still needs to reach 18.
- The auctioneer can pause, undo a bid, edit the price, restart a player, sell now, mark unsold, edit or reverse sales, and bring unsold players back.

## How it works
The auctioneer's browser runs everything: the clock, the rule checks and the auction state. It also saves the state in that browser. Phones connect to it directly over WebRTC using [PeerJS](https://peerjs.com). The free public PeerJS service introduces the devices to each other. No server or database is needed.

- If the auctioneer's tab reloads, the clock pauses and phones reconnect by themselves.
- Some strict office or college networks block WebRTC. If a phone can't connect, try mobile data.
- If the connection service is down, the auctioneer can still bid for everyone from the main screen.

## Hosting
These are static files. With GitHub Pages: push the repo, go to *Settings → Pages*, and deploy from the `main` branch at the root (`/`).

Libraries are bundled in `vendor/`: PeerJS 1.5.4 (MIT) and qrcode-generator 1.4.4 (MIT).
