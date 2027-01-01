---
layout: post
title: 'healthie: a health check for Express in one line'
date: 2020-11-07
last_modified_at: 2026-12-31
description: 'A small Express middleware that adds a /health endpoint to your app.'
permalink: /blog/express-health-check-middleware/
---

`healthie` is a small, open source middleware that adds a `/health` endpoint to an Express app. Load balancers and uptime monitors can call it to check that your app is running.

## Install it

{% highlight shell %}
npm install @kunalnagarco/healthie
{% endhighlight %}

## Use it

{% highlight js %}
const express = require('express');
const { handleHealthCheck } = require('@kunalnagarco/healthie');

const app = express();

app.use(handleHealthCheck());

app.listen(3000);
{% endhighlight %}

Visit `/health` and you'll get a `200` response with this:

{% highlight json %}
{
  "uptime": 36.883064168,
  "status": "OK"
}
{% endhighlight %}

`uptime` is how long the process has been running, in seconds. If it keeps going back to zero, your app is restarting.

## What it doesn't do

It only tells you that the process is up and answering requests. It doesn't check your database or anything else your app depends on, and it doesn't handle graceful shutdown. If you need those, Express [recommends some good options](https://expressjs.com/en/advanced/healthcheck-graceful-shutdown/).

## Why I built it

Those packages are well maintained, but they did a lot more than I needed. I also built this to dive into how Express middleware works.

The code is [on GitHub](https://github.com/kunalnagarco/healthie). Feel free to use it, fork it or [suggest something](https://github.com/kunalnagarco/healthie/issues).
