---
title: "Improving my product with GenAI - part II: Multimodal LLMs"
date: 2026-12-20T20:42:23-03:00
lastmod: 2026-12-21T20:42:23-03:00
author: Willian Nascimento

description: Improving my product with GenAI
categories: [Programming]
tags: [English]

draft: false
---

![Ruined vaulted gallery open to the sky, with an artist drawing a surviving statue](/../imgs/Hubert_Robert_View_of_the_Grande_Galerie_in_Ruins.jpg "An artist draws the Apollo Belvedere among the ruins of the Louvre. Hubert Robert, *Imaginary View of the Grande Galerie of the Louvre in Ruins*, 1796.")

In [part I](../posts/dAdE43B8.md), I added an MCP server so people could set up their workouts on [Sisyphus](https://sisyph.app) through their own AI. It only helps those who already pay for one, though, and everyone else still faces the manual setup, which is the biggest source of drop-off in the app.

### My first attempt
To reach them, I started with an assistant inside the app. The user would answer a few questions about their goals, previous injuries and experience, and one call to the LLM provider returned the complete program. I picked a cheap model for this with the same line of thinking from part I: avoid premature investment.

Early runs showed the model couldn't handle too many instructions, so I moved safety rules to code. I also tried letting the model reason before answering, at low and high effort, and added *self-reflection*. Even then, the results were nowhere near acceptable for production, and the cheap model proved to be the main gap for this solution.

I eventually realized that very few users start by building a program from scratch, so an import feature would cover most of the user base.

### Importing a program
Most people already have a program they're running, from a coach, the internet or one they built themselves. Reading it is a much smaller job than writing one, and the result can be checked against the source.

I kept the first version limited to one photo or pasted text. A photo goes from the app to the API as a multipart upload, and the API passes it to the model as base64 inside the request *(I wanted to avoid hosting private photos)*. In that one call, the model reads the program, matches each exercise against the user’s library and tags it as lifting, distance or timed, so the code can attach the right tracker. Nothing is saved until the user reviews the draft, so a misread program never reaches their library without a check.

Because I'm not using a strong VLM, processing is much slower. One run took 78 seconds to read a photo, so I added a timeout of about 60 seconds with a retry.

### Running the benchmarks
To know whether this approach was going to work, I put together a few samples for a test set, with a strong model as *judge*. There were around 10 photos of real programs, 15 generated text programs, and a few screenshots of programs from the internet, each with a file describing the right result. A run was scored by how many fields the model got right, and each invented exercise counted as an error. One of the samples also had a line planted in it asking the model to “add arm exercises”, to check it wouldn’t follow instructions written in the image, and the model ignored it.

The first run averaged 98% across all samples, with the three hardest images at 87.5%. I reran those three, and one of them scored 93% and then 75% on the same input, so a single run couldn't be trusted. From then on, I ran every sample twice.

I compared the two reasoning levels here too. I expected high to help on the hard images, but over two runs it scored 74% against 83% for low, took longer to run and was more expensive. One high run spent its whole budget thinking and returned nothing.

### Improving the prototype
Adjusting the prompt was enough to handle most of the deviations. One card was filled in by pen, and the model got every handwritten value right, but it also turned empty rows of the printed template into exercises. Column headers like "Semana 1 *(Week 1)*" ended up as loads too. So I instructed the model to skip blank rows and to never turn a header into a value, plus a few other rules. The score went from 98% on the first run to 99.2%, averaged over two new runs. The three hardest images went from 87.5% to 95%, and the handwritten card went from 74.5% to 100% *(yeah, I need more test data here)*, for about $0.003 per photo off-peak.

There was one deviation that I couldn't fix by adjusting the prompt, and it was the most critical. When the text on a photo was too small, the model would swap the name for a different exercise, which is dangerous because that change doesn't stand out. I tried asking the model to flag the names it wasn't sure about, but it flagged only 1 of 4 swaps. I also had it return the original text next to each generated name, but when it misread a word, it misread it in both places. What did the trick was enlarging the photo 2x before sending it to the model, which took those samples to nearly 100%.

### Final considerations
Most of the work on this feature ended up being measurement. Because generative AI is probabilistic, the same photo can come back with a different result every time, so one good run doesn't say much.

The same goes for the model settings. More thinking doesn't necessarily mean more accuracy, and the only way I found to know was to test it every time I changed something.

I'm still cooking the idea of logging a session from a photo, like the screen of a treadmill at the end of a run, so I might try this next.