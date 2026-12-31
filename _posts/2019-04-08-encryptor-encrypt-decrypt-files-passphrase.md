---
layout: post
title: 'encrypt0r: encrypt and decrypt files with a passphrase'
date: 2019-04-08
last_modified_at: 2026-12-31
description: 'A free, open source desktop app for Mac, Windows and Linux that encrypts files with a passphrase.'
permalink: /blog/encryptor-encrypt-decrypt-files-passphrase/
---

Sometimes you need a quick way to lock a file with a passphrase, and your operating system doesn't make that easy. encrypt0r is a small desktop app that does it: drag in a file, type a passphrase and you get an encrypted copy. Do the same in reverse to get your file back.

{% include components/lightbox-img.html src="/assets/img/blog/encryptor-encrypt-decrypt-files-passphrase/encrypt0r-home.webp" alt="encrypt0r home screen with links to encrypt or decrypt files" width="602" height="322" loading="eager" %}

It's free and [open source](https://github.com/kunalnagar/encrypt0r). I started it to explore [Electron](https://www.electronjs.org/) and learn about cryptography.

## Download

- [Mac (Apple silicon)](https://github.com/kunalnagar/encrypt0r/releases/latest/download/encrypt0r-mac-m1.zip)
- [Mac (Intel)](https://github.com/kunalnagar/encrypt0r/releases/latest/download/encrypt0r-mac.zip)
- [Windows (64-bit)](https://github.com/kunalnagar/encrypt0r/releases/latest/download/encrypt0r-windows-x64.zip)
- [Windows (32-bit)](https://github.com/kunalnagar/encrypt0r/releases/latest/download/encrypt0r-windows-x86.zip)
- [Linux (Debian package)](https://github.com/kunalnagar/encrypt0r/releases/latest/download/encrypt0r-linux-deb.zip)
- [Linux (64-bit)](https://github.com/kunalnagar/encrypt0r/releases/latest/download/encrypt0r-linux-x64.zip)

These links always point to the latest release.

## Why does my computer warn me about it?

Mac and Windows show an "untrusted developer" warning because the app isn't signed. Signing needs a certificate that costs hundreds of dollars a year. If you'd rather not take my word for it, the source is there to read and build yourself.

## How it works

encrypt0r compresses your file and encrypts it with AES-256. The key comes from your passphrase, which has two consequences:

- **Use a long passphrase.** A short one can be guessed, however strong the encryption is.
- **Don't lose it.** Nobody can recover the file without it, including me.

This began as a learning project and hasn't had a security audit. For highly sensitive files, use a tool that has.

## Found a problem?

Bug reports and ideas are welcome. [Open an issue](https://github.com/kunalnagar/encrypt0r/issues) on GitHub.
