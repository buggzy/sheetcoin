# SHEETCOIN token contract

The canonical token source is
[`contracts/Sheetcoin.solx`](contracts/Sheetcoin.solx), which is rendered by
the site.

## Translate Solx

Install dependencies, then regenerate the Solidity source with:

```bash
npm install
npm run solx:translate
```

`npm run build` always performs this translation before invoking Hardhat.

## Run locally

```bash
python3 -m http.server 8000
```

## Compile

```bash
npm install
npm run build
```
