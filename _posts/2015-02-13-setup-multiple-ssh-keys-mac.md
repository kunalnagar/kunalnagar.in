---
layout: post
title: 'Set up multiple SSH keys on a Mac'
date: 2015-02-13
last_modified_at: 2026-12-31
description: 'Use separate SSH keys for your work and personal GitHub accounts on the same Mac.'
permalink: /blog/setup-multiple-ssh-keys-mac/
---

GitHub won't let you add the same SSH key to two accounts. If you have a work account and a personal one on the same Mac, you need a key for each, and a way to tell SSH which one to use.

The trick is a few lines in `~/.ssh/config`. This guide assumes your personal key already works and adds a second one for work.

## 1. Create the second key

{% highlight shell %}
ssh-keygen -t ed25519 -C "you@work.example" -f ~/.ssh/id_ed25519_work
{% endhighlight %}

The `-f` flag gives the key its own file name, so it won't overwrite the one you already have. Set a passphrase when asked, then save it to your keychain so you don't have to type it every time:

{% highlight shell %}
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_work
{% endhighlight %}

## 2. Add it to GitHub

Copy the **public** key (the one ending in `.pub`):

{% highlight shell %}
pbcopy < ~/.ssh/id_ed25519_work.pub
{% endhighlight %}

Sign in to your work account and paste it under **Settings > SSH and GPG keys > New SSH key**.

## 3. Give the work account a nickname

Add this to `~/.ssh/config`:

{% highlight text %}
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
  AddKeysToAgent yes
  UseKeychain yes
{% endhighlight %}

`github-work` is a made-up name. When SSH sees it, it connects to `github.com` with your work key. `IdentitiesOnly` matters: without it, SSH may offer your personal key first and GitHub will sign you in to the wrong account.

Check that it works:

{% highlight shell %}
ssh -T git@github-work
{% endhighlight %}

GitHub should greet you with your work username.

## 4. Use the nickname in your repos

Swap `github.com` for `github-work` when you clone a work repo:

{% highlight shell %}
git clone git@github-work:your-company/your-repo.git
{% endhighlight %}

For a repo you've already cloned, change the remote:

{% highlight shell %}
git remote set-url origin git@github-work:your-company/your-repo.git
{% endhighlight %}

Personal repos keep using `github.com` as before.

## One more thing: your commit email

The SSH key decides who can push. It doesn't decide whose name is on the commit. Set your work email inside each work repo, or your personal one will show up there:

{% highlight shell %}
git config user.email "you@work.example"
{% endhighlight %}

GitHub's [SSH documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) covers the rest, including Windows and Linux.
