---
layout: post
title: 'Customize your Bash prompt (and Zsh too)'
date: 2019-02-23
last_modified_at: 2026-12-31
description: 'A minimal terminal prompt that shows your user, path and Git branch, explained line by line for Bash and Zsh.'
permalink: /blog/customize-bash-prompt/
---

I like a minimal prompt. I'm not into colours. I'm not into fancy fonts. I want it to tell me where I am so I can get on with my work.

This is what macOS gave me by default:

{% include components/lightbox-img.html src="/assets/img/blog/customize-bash-prompt/default-prompt.webp" alt="Default macOS terminal prompt showing the machine name and username" width="589" height="370" loading="eager" %}

I can't stand it. Why do I need to see my machine name every time I open the terminal? [Phooey](https://www.merriam-webster.com/dictionary/phooey).

And when I'm in a Git repo, it doesn't even show the branch. Double phooey.

{% include components/lightbox-img.html src="/assets/img/blog/customize-bash-prompt/default-prompt-git-repo.webp" alt="Default macOS prompt inside a git repository, with no branch name in the prompt" width="590" height="374" %}

## What I use instead

{% include components/lightbox-img.html src="/assets/img/blog/customize-bash-prompt/custom-prompt.webp" alt="Customized prompt showing the username, current path and git branch, with the cursor on its own line" width="575" height="458" %}

It shows three things:

- **Who I am**, which is handy when switching between root and a normal user
- **The full path.** Yes, FULL.
- **The Git branch**, if I'm in a repo

It leaves out the machine name, the date, 10 billion colours and emoji. (Well...)

## Just give me the code

First, check which shell you have by running `echo $SHELL`. Macs have used Zsh by default since macOS Catalina.

Both versions need this function:

{% highlight shell %}
git_prompt() {
  local branch
  branch="$(git symbolic-ref --quiet --short HEAD 2> /dev/null ||
    git rev-parse --short HEAD 2> /dev/null)" || return
  echo " (${branch})"
}
{% endhighlight %}

**For Bash**, put the function in `~/.bash_profile` and add this below it:

{% highlight shell %}
PS1="\n[\u] at \w\$(git_prompt)\n=> "
{% endhighlight %}

**For Zsh**, put the function in `~/.zshrc` and add this below it:

{% highlight shell %}
setopt PROMPT_SUBST
PROMPT=$'\n[%n] at %~$(git_prompt)\n=> '
{% endhighlight %}

Open a new terminal window and you're done. If you want to know what this gibberish means, read on.

## How it finds the branch

The function tries two commands. The first one covers the normal case:

{% highlight shell %}
$ git symbolic-ref --quiet --short HEAD
updates-v3
{% endhighlight %}

`HEAD` is Git's pointer to what you have checked out. It usually points to a branch, and `git symbolic-ref` tells you which one. `--short` turns `refs/heads/updates-v3` into `updates-v3`, and `--quiet` stops it complaining when `HEAD` isn't a branch.

That happens when you check out a specific commit, known as a detached `HEAD`. A lot of prompts you'll find online break here. The `||` means "if that failed, try this", so we fall back to the short commit ID:

{% highlight shell %}
$ git rev-parse --short HEAD
f439904
{% endhighlight %}

If both fail, you're not in a Git repo. `return` leaves the function and the prompt shows nothing extra.

The `2> /dev/null` parts throw away error messages. Without them, you'd see "not a git repository" every time you pressed Enter in a normal folder.

## How the prompt is put together

Bash reads the prompt from a variable called `PS1`. Zsh calls it `PROMPT` and has its own codes:

| Bash | Zsh  | What it shows                          |
| ---- | ---- | -------------------------------------- |
| `\n` | `\n` | A new line                             |
| `\u` | `%n` | Your username                          |
| `\w` | `%~` | The current path, with `~` for home    |

Two details are easy to get wrong:

- In Bash, the backslash in `\$(git_prompt)` matters. Without it, the function runs once when the terminal opens and you're stuck with that branch name. With it, the function runs every time the prompt is drawn.
- In Zsh, `setopt PROMPT_SUBST` does the same job, and the single quotes stop the function from running too early.

That's all of it. Now change it to suit you. Add the 10 billion colours if you must.
