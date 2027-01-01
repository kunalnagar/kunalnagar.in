---
layout: post
title: 'Generate your resume as a PDF, text file and web page from one JSON file'
date: 2023-01-02
last_modified_at: 2026-12-31
description: 'Keep your resume in one JSON file and generate every other format from it automatically.'
permalink: /blog/resume-generator/
---

When a recruiter gets in touch, I send them to this website. They can read my resume on the [homepage](/), or download it as a [PDF](/assets/downloads/Resume-KunalNagar.pdf) or a [text file](/assets/downloads/Resume-KunalNagar.txt).

I used to update the PDF and the text file separately. I'm a lazy developer, so now I edit one JSON file and everything else is generated from it.

## One source of truth

All the content lives in [`resume.json`](https://github.com/kunalnagar/kunalnagar.in/blob/master/_data/resume.json). Here's a shortened version:

{% highlight json %}
{
  "bio": {
    "name": "KUNAL NAGAR",
    "title": "Frontend engineer, writing JavaScript since 2013"
  },
  "skills": [["Docker", "CircleCI", "GitHub Actions"]],
  "experiences": [
    {
      "title": "CircleCI",
      "position": "Senior Frontend Engineer",
      "location": "Toronto",
      "tenure": "Feb 2021-Feb 2022",
      "points": ["Follow accessibility (a11y) guidelines to meet AA requirements"]
    }
  ]
}
{% endhighlight %}

I picked JSON because it's easy to read and edit, and almost any tool can work with it. The file holds the content and says nothing about how it should look.

## The web page

This site is built with Jekyll, which can read JSON files from a `_data` folder. The [homepage template](https://github.com/kunalnagar/kunalnagar.in/blob/master/index.html) loops over the data, so there's no script to write.

## The text file

This one needs no libraries. The [script](https://github.com/kunalnagar/kunalnagar.in/blob/master/scripts/resume/create_text_file.js) reads the JSON, fills in a template string and writes it to disk.

## The PDF

For this I used [PDFKit](https://pdfkit.org/), which was the easiest library to get started with. You describe the document from top to bottom:

{% highlight js %}
function renderBio() {
  doc.fontSize(18).font('Helvetica-Bold').text(json.bio.name);
  doc.fontSize(14).font('Helvetica-Oblique').text(json.bio.title);
}
{% endhighlight %}

There's a function like this for each section. The [full script](https://github.com/kunalnagar/kunalnagar.in/blob/master/scripts/resume/create_pdf_file.js) is about 80 lines long.

## Making it automatic

I could run the scripts myself and commit the files, but I know I'd forget. So they're part of the build:

{% highlight json %}
{
  "scripts": {
    "build": "npm run scripts:resume:create && npm run build:jekyll",
    "scripts:resume:create": "node scripts/resume/create_text_file.js && node scripts/resume/create_pdf_file.js"
  }
}
{% endhighlight %}

GitHub Actions runs `npm run build` on every deploy. I change the JSON, merge it, and all three versions are up to date a few minutes later.

## Use it for your own resume

You'll need [Node.js](https://nodejs.org/en/). Copy the [scripts folder](https://github.com/kunalnagar/kunalnagar.in/tree/master/scripts/resume) and `resume.json`, install `pdfkit`, and replace my details with yours. If you need another format, such as `.docx`, write one more script that reads the same file.
