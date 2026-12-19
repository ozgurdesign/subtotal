# Subtotal

A Mac app that adds up your subscriptions.

**[Download the latest version](https://github.com/ozgurdesign/subtotal/releases/latest)** · [ozgur.ca](https://ozgur.ca/projects/subtotal)

![Subtotal for macOS](screenshots/subtotal.gif)

## What it does

The menu bar shows what your subscriptions cost per month, and its panel lists the next five renewals. The window shows them as a list or on a calendar. Before each renewal a reminder asks whether to keep the subscription. **Cancel Now** opens the cancel page you saved for it, and **I Cancelled It** moves it to your history, where it stays for a year.

## Currency

Totals are in a home currency you choose in Settings. It starts as your Mac's region currency. Each subscription can be billed in its own currency, and Subtotal converts it at the European Central Bank's daily rate, which covers 30 currencies. Type a rate in Settings to use your own instead, for example one that includes your card's foreign transaction fee, or one for a currency the bank doesn't publish.

## Download

Each release has one disk image, `Subtotal-<version>.dmg`, for macOS 14 Sonoma and later, on Apple silicon and Intel.

The "Source code" links GitHub adds to every release only contain this README and the licence. The app is the `.dmg`.

## First launch

Open the disk image, drag Subtotal to Applications and open it. The app is signed and notarized by Apple, so macOS opens it without the Privacy & Security detour. macOS asks for permission to show notifications once you add a subscription with a reminder.

## Privacy

Your subscriptions stay on your Mac. Each day you make a change, a copy goes to your iCloud Drive, unless you turn backups off in Settings. The only network request downloads the European Central Bank's exchange rates once a day, and you can turn that off too. The app collects nothing.

## About this repository

This repository hosts releases only. The source code is not public, and issues and pull requests are turned off.

## Licence

Subtotal by [Oz Gultekin](https://ozgur.ca) is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). See [LICENSE](LICENSE).
