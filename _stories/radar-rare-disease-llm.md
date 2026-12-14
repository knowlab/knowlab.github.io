---
layout: story
title: "Can an open AI model help doctors spot rare diseases sooner?"
summary: "RaDaR, an open-source reasoning model for rare-disease diagnosis, raised physicians' diagnostic accuracy by 21.4 percentage points in a randomized trial."
topics: [clinical-text]
areas: [rare-diseases]
paper_title: "A reasoning large language model for rare-disease diagnosis - a randomized AI physician-assistance trial"
paper_url: https://doi.org/10.1038/s41591-026-04765-0
authors: Chen et al.
venue: "Nature Medicine, 2026"
news: radar-nature-medicine
image: img/news/radar-nature-medicine.png
byline: by the KnowLab team
date: 2026-12-09
---
## The question

Rare diseases are individually uncommon but together affect millions of people, and many patients wait a long time for a correct diagnosis. Language models could help doctors think of the right condition sooner. But the best ones are often too large to run inside a hospital, and there are few real cases to train them on. Can we build a model that is small enough to deploy, and show that it actually helps doctors?

## What this is

This is a large collaborative study, and we contributed as part of the wider team. The team built RaDaR (Rare Disease Navigator), an open-source reasoning model with 32 billion parameters. It was trained on about 49,000 publicly available case descriptions, plus more than 100,000 synthetic cases created to cover the long tail of very rare diseases.

## What they found

On public benchmarks and four external datasets, RaDaR did better than the other open-source models tested, including a model more than twenty times its size. Looking back at real patient records, it put the final diagnosis in its top five suggestions before doctors had documented suspecting it in 61.1% of cases. On average that was about 1.9 months earlier, roughly half of the time between a patient first presenting and the diagnosis being suspected. In a randomized trial, doctors who used RaDaR were 21.4 percentage points more accurate at diagnosing rare diseases than doctors who used internet search alone.

## Why it matters

Showing a benefit in a randomized trial, not only on benchmarks, is what moves a diagnostic AI from promising to credible. The synthetic training data also offers a way forward where real cases are scarce. As always, the next questions are about reliability: knowing when such a model is likely to be wrong, and making sure doctors can tell.
