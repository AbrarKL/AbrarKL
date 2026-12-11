# Abrar Lone

Software engineer and final-year Computer Science student at UWE Bristol, predicted a First. I'm looking for a graduate software engineering role from summer 2027.

At 17 I co-founded CodeYellow and built its entire backend: an Electron and Node.js desktop app that automated sneaker raffle entries on 51 retailer sites, used by 2,253 customers in 40 countries. [Read the case study](https://abrarlone.dev/codeyellow.html).

## What I'm building now

**Loss recovery in low-latency game streaming** (final-year project, C++)

A game-streaming system built from scratch on Windows: DXGI screen capture, video encoding, a custom UDP transport, and a loss simulator that replays the same bursty packet loss from a seed. I'm comparing forward error correction, selective retransmission and encoder intra-refresh against a no-recovery baseline over 120 runs, measuring tail latency, recovery time and quality (VMAF).

## Projects

- **[CodeYellowRaffle2](https://github.com/AbrarKL/CodeYellowRaffle2)**: version 2 of CodeYellow, with 51 retailer integrations, bulk task creation and licence keys tied to a machine.
- **[CodeYellowRaffle](https://github.com/AbrarKL/CodeYellowRaffle)**: version 1, with one-click entry across 42 retailer integrations.
- **[Paragon apartment management system](https://github.com/charjofra/Paragon-Apartment-Management-System)**: a Python desktop app for managing apartments, leases, payments and maintenance across six user roles, built by a team of five at UWE. I wrote all six role dashboards and the services behind them in Python and MySQL, plus the pytest unit tests.
- **[ShopifyAutoCheckout](https://github.com/AbrarKL/ShopifyAutoCheckout)**: completes a Shopify checkout in about four seconds using only HTTP requests, with no browser.
- **[Akamai-Generator](https://github.com/AbrarKL/Akamai-Generator)**: reverse engineering Akamai's bot-detection script, 880 lines of obfuscated JavaScript. Esprima and Escodegen only made it readable; I then traced its logic by hand and rewrote it from scratch in Node.js as a generator that builds the same sensor data, including its encoding and checksum steps.

I also wrote up [what keeping 51 integrations alive taught me about brittle code](https://abrarlone.dev/brittle-code.html).

## Languages and tools

- **Main:** JavaScript, Node.js, C++, SQL
- **Also used:** Python, PHP, C#
- **Testing:** pytest, unittest
- **Tools:** Git, Electron, Stripe

## Get in touch

[abrarlone.dev](https://abrarlone.dev) | [LinkedIn](https://www.linkedin.com/in/abrar-lone) | abrarlone01@outlook.com
