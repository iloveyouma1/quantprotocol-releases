# QuantProtocol — Downloads

Official builds of the [QuantProtocol](https://quant-protocol-one.vercel.app) companion tools.
The platform source is private; this repository hosts compiled releases only.

## Desktop Widget (Windows / macOS)

Always-on-top tray monitor for your QuantProtocol engine: live equity & floating
P&L, today's result, sparkline, open positions, recent trades, native
notifications on closed trades and risk halts, Start / Stop / panic-Flatten,
compact ticker mode, launch-at-startup, opacity control, global Ctrl+Shift+Q.

**Install:** grab the latest release from the Releases tab →
run *QuantProtocol-Widget-Setup.exe* (installer) or the *Portable* build.
Sign in with your console email/password plus your QuantProtocol site URL.
Pick Simulator or MT5-account scope. Done.

macOS: builds are produced with `npm run dist:mac` from the platform source
(available to buyers/operators).

## MT5 Execution Agent

The agent executes armed strategies on your MetaTrader 5 account (demo or
live) with the platform's risk gates and audit trail. It ships with the
platform source / buyer handover package — see the
[site](https://quant-protocol-one.vercel.app) for details.
