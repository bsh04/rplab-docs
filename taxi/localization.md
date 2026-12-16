# Localization

All texts - notifications, menus, the meter, the tablet and the phone app - come from the JSON files in
`locales/`. They are not escrowed: you can edit any wording or add a language.

## Languages

| Language | Code | File |
|---|---|---|
| English | `en` | `locales/en.json` |
| Russian | `ru` | `locales/ru.json` |
| German | `de` | `locales/de.json` |
| French | `fr` | `locales/fr.json` |
| Spanish | `es` | `locales/es.json` |
| Brazilian Portuguese | `pt-br` | `locales/pt-br.json` |
| Polish | `pl` | `locales/pl.json` |
| Turkish | `tr` | `locales/tr.json` |
| Italian | `it` | `locales/it.json` |
| Dutch | `nl` | `locales/nl.json` |
| Czech | `cs` | `locales/cs.json` |

All files have the same keys (about 1000 strings in 22 sections).

## How the language is chosen

`Config.Locale` in `config.lua`:

| Value | Result |
|---|---|
| `'auto'` (default) | Follows the ox_lib convar `ox:locale` |
| A code, e.g. `'de'` | That file, whatever `ox:locale` says |

```cfg
# server.cfg
setr ox:locale "de"
```

Use `setr`, not `set`: clients read the convar too.

Notes:

- The language is loaded by ox_lib (`lib.locale`). Current ox_lib versions load `en.json` first and put the
  chosen file over it, so a key missing in your file shows the English text. A key missing everywhere shows
  the key itself (e.g. `tablet.title`).
- With `Config.Locale = 'auto'` the client side follows the client's ox_lib language. If you allow players
  to pick their own language in ox_lib settings (`setr ox:userLocales 1`), client texts (tablet, menus,
  meter) follow their choice, while messages sent by the server use the server's `ox:locale`.
- Set `Config.Locale` in `config.lua`. Changing it in the overrides file has no effect: the language is
  loaded before the overrides run.
- Changing the language needs a resource restart.

## Edit a wording

1. Open the file of your language, e.g. `locales/de.json`.
2. Find the text and change only the value on the right. Keep the key and the JSON syntax (quotes, commas).
3. Restart the resource (`restart rplab-taxi`), or the server.

```json
"menu": {
    "title": "Taxi",
    "line_on": "Go on the line",
```

Keys are grouped by section: `menu`, `meter`, `error`, `order`, `ride`, `rating`, `tariff`, `support`,
`admin`, `robbery`, `tablet`, `depot`, `rides`, `complaint`, `leaders`, `timeofday`, `balance`, `events`,
`phone` and a few small ones. In code a key is referenced as `section.key`, e.g. `menu.title`.

Your edits are lost when you replace the resource with a new version. Keep a copy of changed files, and
compare with the new `en.json` after an update: new keys appear there first.

## Placeholders

Many strings contain placeholders that the code fills in:

| Placeholder | Filled with |
|---|---|
| `%s` | Text or a number as is (names, amounts with the currency symbol, tariff names...) |
| `%d` | Whole number |
| `%.1f`, `%.2f` | Number with 1 or 2 decimals (ratings, miles) |
| `%g` | Number without trailing zeros |
| `%%` | A literal `%` sign |

Rules:

- Keep **the same placeholders in the same order** as in `en.json`. The values are inserted by position;
  you can't reorder them, so rephrase the sentence instead.
- Don't change the type (`%d` to `%s` and so on) and don't remove one. A wrong or missing placeholder can
  show the wrong value or raise a Lua error when the message is shown.
- Write a literal percent sign as `%%`.

```json
"tariff": {
    "err_rating": "Rating %.1f is required, yours is %.2f",
    "err_funds": "Not enough money in the bank: %s%d needed"
}
```

In `err_funds` the `%s` is the currency symbol and `%d` the amount.

## Names tied to the config

Some keys are built from ids in `config.lua`. If you add or rename the item in the config, add the key in
every language you use:

| Config | Key |
|---|---|
| Tariff `id` in `Config.Tariffs` | `tariff.<id>` (name), `tariff.<id>_perk` (description) |
| Period `id` in `Config.TimeOfDay.periods` | `timeofday.<id>` (falls back to the id itself) |
| `key` in `Config.Rides.places` | `rides.place_<key>` (or give the place a plain `label` instead) |
| Reason in `Config.Points.reasons` | `support.reason_<id>` |
| Cautious passenger phrases | `ride.cautious_1`, `ride.cautious_2`, ... - used up to the first missing number, so you can add or remove phrases |

## Add a language

1. Copy `locales/en.json` to `locales/<code>.json`, e.g. `locales/sv.json`. The code is any name you like;
   it must match the file name.
2. Translate the values. Keep every key, keep the section structure, keep placeholders as described above.
3. Select it: `setr ox:locale "sv"` with `Config.Locale = 'auto'`, or `Config.Locale = 'sv'`.
4. Restart the resource.

The resource ships every file in `locales/` to clients (`locales/*.json` in `fxmanifest.lua`), so a new file
needs no other change.

## Tablet and phone app texts

The tablet and the phone app page (NUI) don't have texts of their own. When the page loads, the client sends
it the same locale dictionary (`lib.getLocales()`), together with `Config.Currency` and `Config.AppName`.
Edit the JSON files and both the in-game messages and the tablet change.

## Currency

Money amounts show `Config.Currency` (default `'$'`) in front of the number, e.g. `$12 500`. The symbol is
passed into the texts as a value (usually a `%s` placeholder next to the amount), so it is set once in the
config, not in the locale files.

```lua
Config.Currency = '€'
```

The currency symbol is display only: amounts are your framework's money.

## Distance and speed units

Distances are always measured in **miles** and speeds in **mph**, whatever the language. Locale files only
change the unit label (`tablet.mi` = `"%s mi"`, `meter.distance` = `"Miles"`, `meter.rate` = `"Per mile"`,
and texts like `"in a hurry, ~%d mph"`). Writing "km" in a label doesn't convert the numbers.
