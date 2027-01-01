# 21 Wallet

[21 Wallet](https://21-wallet.com) is a Bitcoin-only self-custody wallet for iPhone and Android.

- [App Store](https://apps.apple.com/app/id6804453821)
- [Google Play](https://play.google.com/store/apps/details?id=media.paxa.btcwallet)

## What is here

`release/version.json` is the signed file the apps read to learn about a new version. This is the
second copy, used when the first address cannot be reached. `release/version.manifest.json` is the
same content, readable and without the signature.

The apps ignore any copy we did not sign, and the file holds no links.

The open-source wallet core is at
[paxamedia/21wallet-core](https://github.com/paxamedia/21wallet-core).
