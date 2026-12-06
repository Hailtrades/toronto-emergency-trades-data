---
title: "What 2,600 Toronto-area plumbers publish about prices"
description: "Almost none. A look at call-out and after-hours fees in an open dataset of Toronto and GTA plumbers."
tags: opendata, toronto, dataviz, python
canonical_url: https://github.com/Hailtrades/toronto-emergency-trades-data/blob/main/docs/what-toronto-plumbers-publish-about-prices.md
---

I once paid a plumber $450 to snake a drain, and nobody gave me a price before he started. I only saw the number when the job was done.

So when we built Hailtrades, a free directory of emergency plumbers and electricians in Toronto and the GTA, I wanted to count how many of them tell you what a visit costs before you call.

Here is what the data says. Everything below comes from the open dataset we publish (CC BY 4.0), snapshot of 2026-12-06 with data checked between 2026-11-26 and 2026-12-05. You can rerun every number from the CSVs.

## The numbers

The dataset has 7,723 listings. 2,634 are plumbers (2,597 plumber only, 37 who also do electrical). Of those plumbers:

- 1,097 say on their own site or profile that they answer 24/7.
- 5 publish a dollar amount for an after-hours call-out. They range from $79 to $295, and the middle one is $199.
- 20 publish a business-hours call-out fee. The range is $45 to $400 and the median is about $113.
- 6 publish an hourly rate. The median is $95, but the two highest are $255 and $290.
- 392 say quotes are free. That is a different thing from publishing a price, and I count it separately.
- 39 publish at least one dollar fee of any kind.

So roughly 1.5 percent of plumber listings show any price at all, and 0.2 percent show the number you would want at 2 a.m. The sample behind each median is small. I would not build a pricing model on five data points, and I would not quote the $199 as what a night visit costs. It is what the five that publish one say.

One more gap: 92 of the 2,597 plumber-only listings show a licence number. For electricians it is 3,368 of 5,089. Plumbers rarely show one. That is as published by the business, not checked by me; for the register-matched version see the [licence check page](https://hailtrades.com/licence-check).

## How the fees were collected

A fee only counts if a business stated an amount, on its own website or in an answer to a plain enquiry. If a business lists several amounts, I use the lowest. A free visit counts as $0 and is flagged separately. Each row in `fees.csv` keeps its source URL and the date it was observed, so you can check any of them.

Some things this does not tell you:

- A published fee is not what you will be charged. Weekend, distance and parts all change the bill.
- A missing fee is not a high fee. It means I could not find one.
- The dataset leaves out review text and star ratings, because the source sites do not allow reuse.

## Why I think the gap matters

The cost of a visit is the one fact a person in a flooded kitchen cannot judge. They can't tell $90 from $300, and the plumber knows that. With this few published prices I can't say anything reliable about which plumbers are cheap or expensive.

If you work with local data, the part I would enjoy seeing someone else do is the join: fees against neighbourhood, against 24/7 claims, against licence data. The files are small enough to open in a spreadsheet.

## Get the data

- Open data (CSV and JSON): https://hailtrades.com/data
- GitHub repo with the data dictionary: https://github.com/Hailtrades/toronto-emergency-trades-data
- How the data is collected: https://hailtrades.com/methodology
- What a plumber costs in Toronto, with the same figures in plain language: https://hailtrades.com/emergency-plumber-cost-toronto

If you find an error in a listing, write to support@hailtrades.com and it gets corrected. Cite the dataset as: Hailtrades (hailtrades.com). Toronto/GTA emergency trades directory. https://hailtrades.com/data. CC BY 4.0.

Malcolm Wyllie, founder of Hailtrades, Toronto.
