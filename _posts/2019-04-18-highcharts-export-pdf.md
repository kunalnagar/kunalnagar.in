---
layout: post
title: 'Export multiple Highcharts graphs to one PDF'
date: 2019-04-18
last_modified_at: 2026-12-31
description: 'Put several Highcharts graphs into a single PDF in the browser, with no server involved.'
permalink: /blog/highcharts-export-pdf/
---

I once had to turn a page full of graphs into a single, good-quality PDF without using a server. The graphs were made with Highcharts, which can export to PDF, but only one graph at a time:

{% include components/lightbox-img.html src="/assets/img/blog/highcharts-export-pdf/highcharts-export-menu.webp" alt="Highcharts area chart with the export menu open, listing PNG, JPEG, PDF and SVG downloads" width="828" height="422" loading="eager" %}

That's no help if you have a dashboard. Here's how to put all of them in one file.

My original solution from 2019 relied on Highcharts internals that have since changed. This version is shorter and works with Highcharts 13.
{: .note}

## The idea

1. Ask Highcharts for each chart as an SVG
2. Draw that SVG onto a canvas and save it as a PNG
3. Add each PNG to its own page in the PDF

Everything happens in the browser, so your chart data never leaves it.

## Setup

You need Highcharts, its exporting module and [jsPDF](https://github.com/parallax/jsPDF):

{% highlight html %}
<script src="https://cdn.jsdelivr.net/npm/highcharts@13/highcharts.js"></script>
<script src="https://cdn.jsdelivr.net/npm/highcharts@13/modules/exporting.js"></script>
<script src="https://cdn.jsdelivr.net/npm/jspdf@4/dist/jspdf.umd.min.js"></script>
{% endhighlight %}

## Turn a chart into an image

The exporting module adds a `getSVG` method to every chart. You can pass it a size, so the exported version doesn't depend on how wide the browser window is:

{% highlight javascript %}
async function chartToPng(chart, width, height, scale) {
  const svg = chart.getSVG({ chart: { width, height } });
  const url = URL.createObjectURL(new Blob([svg], { type: 'image/svg+xml' }));

  const image = new Image();
  image.src = url;
  await image.decode();

  const canvas = document.createElement('canvas');
  canvas.width = width * scale;
  canvas.height = height * scale;
  canvas.getContext('2d').drawImage(image, 0, 0, canvas.width, canvas.height);

  URL.revokeObjectURL(url);
  return canvas.toDataURL('image/png');
}
{% endhighlight %}

`scale` controls the quality. At `1` the charts look blurry when printed. At `3` they're sharp.

## Build the PDF

Loop over the charts and give each one a page:

{% highlight javascript %}
async function exportCharts(charts, fileName) {
  const width = 800;
  const height = 500;

  const pdf = new jspdf.jsPDF({
    orientation: 'landscape',
    unit: 'px',
    format: [width, height],
    hotfixes: ['px_scaling'],
    compress: true,
  });

  for (const [index, chart] of charts.entries()) {
    if (index > 0) {
      pdf.addPage([width, height], 'landscape');
    }
    const png = await chartToPng(chart, width, height, 3);
    pdf.addImage(png, 'PNG', 0, 0, width, height);
  }

  pdf.save(fileName);
}
{% endhighlight %}

Two of those options are easy to miss:

- `compress` keeps the file size down. Without it, a test PDF with two charts came to 21 MB.
- `hotfixes: ['px_scaling']` makes jsPDF treat pixels correctly. It's off by default to avoid breaking older code.

## Use it

Highcharts keeps a list of every chart on the page, so a button to export all of them is short:

{% highlight javascript %}
document.querySelector('#export').addEventListener('click', () => {
  // Destroyed charts leave gaps in the list, so filter those out
  const charts = Highcharts.charts.filter(Boolean);
  exportCharts(charts, 'dashboard.pdf');
});
{% endhighlight %}

To export only some charts, or change their order, pass your own array instead.

## What about vector graphics?

The charts in this PDF are images, so you can't select the text in them. [svg2pdf.js](https://github.com/yWorks/svg2pdf.js) can keep everything as vectors, but with Highcharts 13 the titles and labels go missing from its output. A high `scale` is the safer choice for now.
