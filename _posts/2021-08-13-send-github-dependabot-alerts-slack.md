---
layout: post
title: 'Send GitHub Dependabot alerts to Slack'
date: 2021-08-13
last_modified_at: 2026-12-31
description: 'A GitHub Action that sends Dependabot alerts to Slack, Microsoft Teams, PagerDuty, Zenduty or email.'
permalink: /blog/send-github-dependabot-alerts-slack/
---

{% include components/lightbox-img.html src="/assets/img/blog/send-github-dependabot-alerts-slack/action-cve-banner.webp" alt="action-cve banner: send GitHub vulnerability alerts to Slack and PagerDuty" width="733" height="329" loading="eager" %}

Dependabot tells you when one of your dependencies has a known vulnerability. But the alert sits in a tab of your repository, where it's easy to miss.

[action-cve](https://github.com/kunalnagarco/action-cve) is an open source GitHub Action that sends those alerts to where your team already is. It started with Slack and PagerDuty, and now supports Microsoft Teams, Zenduty and email as well.

{% include components/lightbox-img.html src="/assets/img/blog/send-github-dependabot-alerts-slack/slack-message.webp" alt="Slack message listing three vulnerable packages with their severity, patched version and a View Advisory button" width="827" height="537" %}

## Set it up for Slack

**1. Turn on alerts.** [Enable Dependabot alerts](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/configuring-dependabot-alerts) for your repository.

**2. Create a token.** The action needs permission to read the alerts. Create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens) with read access to **Dependabot alerts**, and save it as a [repository secret](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) called `PERSONAL_ACCESS_TOKEN`.

**3. Create a webhook.** Set up a [Slack incoming webhook](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/) for the channel you want, and save its URL as a secret called `SLACK_WEBHOOK`. A dedicated channel works best.

**4. Add the workflow.** Save this as `.github/workflows/cve.yml`:

{% highlight yaml %}{% raw %}
name: Check for vulnerabilities

on:
  schedule:
    - cron: '17 9 * * 1-5' # 09:17 UTC, Monday to Friday
  workflow_dispatch: # lets you run it by hand

jobs:
  alerts:
    runs-on: ubuntu-latest
    steps:
      - uses: kunalnagarco/action-cve@v2.0.6
        with:
          token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
          slack_webhook: ${{ secrets.SLACK_WEBHOOK }}
          severity: high,critical
{% endraw %}{% endhighlight %}

Check the [releases page](https://github.com/kunalnagarco/action-cve/releases) for the latest version number. Then open the **Actions** tab, run the workflow by hand and look for the message in Slack.

## Pick a schedule you can live with

The action doesn't remember what it has already sent. Every run sends all the open alerts that match your filters, so a tight schedule turns into noise and people stop reading it. Once each weekday, for high and critical alerts only, is a good place to start.

## Why it runs on a schedule

I wanted this to run the moment an alert appeared. GitHub can send a webhook for that, but I couldn't find a way to start an Actions workflow from it. Checking on a schedule was the next best thing.

## Other destinations

The [README](https://github.com/kunalnagarco/action-cve#destinations) covers Teams, PagerDuty, Zenduty and email, along with organization-wide alerts and the full list of filters.

If something doesn't work, please [open an issue](https://github.com/kunalnagarco/action-cve/issues).
