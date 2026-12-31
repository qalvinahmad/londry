<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="Londry icon"></p>
<h1 align="center">Londry</h1>
<p align="center">Laundry app for an Islamic boarding school, paid from student pocket money.</p>

> The screenshots show the demo mode with made-up students and orders. The app is not deployed to a public address yet.

## Preview

![Londry cover](assets/cover.png)

| | |
|---|---|
| ![Service catalogue](assets/previews/preview-1.png) | ![Saver packages](assets/previews/preview-2.png) |
| ![New order](assets/previews/preview-3.png) | ![Identity and payment](assets/previews/preview-4.png) |
| ![Order details and receipt](assets/previews/preview-5.png) | ![Cashier order board](assets/previews/preview-6.png) |

## Features

- Service catalogue priced per kilogram, piece or pair, with saver packages and automatic discounts
- Garment details for each order: type, colour, condition, stains, special instructions and a photo
- Order tracking from new to collected, with a payment receipt
- Cashier panel with an order board, card registration and student balances
- Payment from pocket money with a passkey, an RFID or NFC card, or face recognition
- Prices recalculated on the server, and payments that cannot be charged twice
- Face matching runs in the browser; no raw photo is sent for verification

## Stack

React, TypeScript, Vite, Supabase, PostgreSQL, face-api.js.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source

The code is in a private repository.

[Watch the demo video](assets/demo.mp4). It uses sample data.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>
