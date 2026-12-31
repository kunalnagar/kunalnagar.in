---
layout: post
title: 'Sign your Git commits and get the Verified badge'
date: 2019-07-31
last_modified_at: 2026-12-31
description: 'Sign Git commits with an SSH or GPG key so GitHub shows them as Verified.'
permalink: /blog/git-verified-commits/
---

Anyone can put your name and email on a commit. Git doesn't check. Signing your commits proves they came from you, and GitHub shows a **Verified** badge next to them:

{% include components/lightbox-img.html src="/assets/img/blog/git-verified-commits/verified-badge.webp" alt="Screenshot showing a verified badge next to commits on GitHub" width="955" height="237" loading="eager" %}

You can sign with an SSH key or a GPG key. If you already push over SSH, use that, because there's nothing new to install. If you already have a GPG key, skip ahead to that section.

## Option 1: sign with an SSH key

You need Git 2.34 or later. Tell Git to sign with SSH, and which key to use:

{% highlight shell %}
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
{% endhighlight %}

Then add the same public key to GitHub under **Settings > SSH and GPG keys > New SSH key**, and set the key type to **Signing Key**. Do this even if the key is already there for pushing. GitHub treats the two uses separately.

## Option 2: sign with a GPG key

This assumes you already have a [GPG](https://gnupg.org/) key. Find its ID:

{% highlight text %}
$ gpg --list-secret-keys --keyid-format=long

/home/kunal/.gnupg/pubring.kbx
------------------------------
sec   rsa4096/ABD83AC02AAC0953 2019-07-31 [SC] [expires: 2035-07-27]
      xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
uid                 [ unknown] Kunal Nagar <you@example.com>
ssb   rsa4096/xxxxxxxxxxxxxxxx 2019-07-31 [E] [expires: 2035-07-27]
{% endhighlight %}

The ID is the part after the slash on the `sec` line. Here it's `ABD83AC02AAC0953`. Give it to Git:

{% highlight shell %}
git config --global user.signingkey ABD83AC02AAC0953
{% endhighlight %}

Then print the public key:

{% highlight shell %}
gpg --armor --export ABD83AC02AAC0953
{% endhighlight %}

Copy all of it and add it to GitHub under **Settings > SSH and GPG keys > New GPG key**:

{% include components/lightbox-img.html src="/assets/img/blog/git-verified-commits/github-gpg-keys.webp" alt="Screenshot showing GPG keys section in GitHub settings" width="998" height="417" %}

## Sign a commit

Add `-S` when you commit:

{% highlight shell %}
git commit -S -m "Testing signed commits"
{% endhighlight %}

You'll forget to do that, so tell Git to sign everything instead:

{% highlight shell %}
git config --global commit.gpgsign true
{% endhighlight %}

Despite the name, this setting works for SSH keys too. If your key has a passphrase, you may be asked for it.

Push the commit and look for the badge.

## If it says Unverified

Check the email first. The one in `git config user.email` has to be a verified email on your GitHub account. For GPG, it also has to match an email on the key.

GitHub's guide to [commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification) has more on this, and GitLab and Bitbucket support signed commits as well.
