---
layout: post
title: 'Run Jekyll locally with Docker'
date: 2019-12-14
last_modified_at: 2026-12-31
description: 'Run a Jekyll site on your computer with one Docker Compose file and no Ruby installation.'
permalink: /blog/setup-docker-jekyll-dev-environment/
---

I got tired of installing a pile of dependencies on my Mac and keeping them all up to date, so I moved my development environments to Docker. Here's how to do it for a Jekyll site, without installing Ruby on your computer.

You need two things:

- [Docker](https://docs.docker.com/get-started/get-docker/)
- A Jekyll site with a `Gemfile`. If you don't have one, [this website](https://github.com/kunalnagar/kunalnagar.in) is a Jekyll site too.

{% include components/lightbox-img.html src="/assets/img/blog/setup-docker-jekyll-dev-environment/repository-in-vscode.webp" alt="Screenshot showing cloned repository in VSCode" width="812" height="1408" loading="eager" %}

My first version of this built a custom image on Ubuntu 18.04 and installed Ruby by hand. The official Ruby image makes all of that unnecessary, so I've replaced it with a single file.
{: .note}

## The Compose file

Save this as `docker-compose.yml` in your site's folder:

{% highlight yaml %}
services:
  jekyll:
    image: ruby:3.4
    working_dir: /site
    volumes:
      - .:/site
      - gems:/usr/local/bundle
    ports:
      - '4000:4000'
    command: bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"

volumes:
  gems:
{% endhighlight %}

Here's what it does:

- **`image`** uses the official Ruby image, so there's no `Dockerfile` to maintain
- **`.:/site`** shares your folder with the container, so Jekyll sees your edits as you save them
- **`gems`** keeps installed gems between runs, so only the first start is slow
- **`ports`** makes the site available on your computer at port 4000
- **`--host 0.0.0.0`** lets Jekyll accept connections from outside the container. Leave it out and the page won't load, even though the logs look fine.

## Start it

{% highlight shell %}
docker compose up -d
{% endhighlight %}

Give it a minute the first time, then open `http://localhost:4000`.

## When something goes wrong

The logs are the first place to look:

{% highlight shell %}
docker compose logs -f
{% endhighlight %}

You can also open a shell inside the container and look around:

{% highlight shell %}
docker compose exec jekyll bash
{% endhighlight %}

If the page loads but your edits don't show up, add `--force_polling` to the end of the `jekyll serve` command. File change events don't always make it into the container.

To stop everything:

{% highlight shell %}
docker compose down
{% endhighlight %}

## If your site needs Node

This one does: a script builds my resume before Jekyll runs. I use [an image with both Ruby and Node](https://github.com/timbru31/docker-ruby-node) for that. The [Compose file for this website](https://github.com/kunalnagar/kunalnagar.in/blob/master/docker-compose.yml) shows the full setup.
