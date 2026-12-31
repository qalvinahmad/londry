# Londry documentation

Londry is a laundry app for the Roudhotul Jannah Islamic boarding school. Students or staff choose a service or a saver package, describe each garment with its colour, condition and stains, and follow the order from received to collected. Payment comes out of the student's pocket money after a passkey (fingerprint or Face ID), a registered RFID or NFC card confirmed by the cashier, or face recognition. Prices are calculated again on the server and each payment has a unique reference, so an order cannot be charged twice. A demo mode runs with sample data and no server.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- There is no public demo or download yet.
- Watch the [demo video](../assets/demo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Service catalogue priced per kilogram, piece or pair, with saver packages and automatic discounts
- Garment details for each order: type, colour, condition, stains, special instructions and a photo
- Order tracking from new to collected, with a payment receipt
- Cashier panel with an order board, card registration and student balances
- Payment from pocket money with a passkey, an RFID or NFC card, or face recognition
- Prices recalculated on the server, and payments that cannot be charged twice
- Face matching runs in the browser; no raw photo is sent for verification

## Platforms and technology

| | |
|---|---|
| Version | 0.1.0 |
| Category | Education |
| Platforms | Web |
| Built with | React, TypeScript, Vite, Supabase, PostgreSQL, face-api.js |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
