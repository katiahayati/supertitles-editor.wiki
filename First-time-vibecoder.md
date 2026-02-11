I created most of this repo in about a day with Claude. Though I am an experienced developer, I didn't write a single line of code, nor did I read 99+% of the code Claude wrote. I've been asked to write about my experience, so here you go.

## Motivation

I put on classical singing recitals and I like to have projected supertitles for the translations of what I'm singing. The core of the problem and the impetus for this work is the brittleness of my previous supertitles authoring workflow. I make a presentation with all the translations, then mark each slide number on the musical score where I want the operator to advance. This is bad in two ways:
- If I change the presentation after I put in the annotations, I have to redo the annotations because the numbers change
- I can't reuse previous supertitles in a new show because the numbers will be wrong.

I could get around this issue by not numbering my cues in the score, but I think this is less operator friendly, particularly if they don't speak the language of the work. If they get off (or I get off by making a mistake and jumping in the score), it's really hard to get back on track.

Last year I had the idea of writing my own system that modularizes the supertitles per work rather than per show, and regenerates cue numbers on demand.

## Why vibecoding?

I tried writing this a year ago but it was Too Much Hassle(tm). I am not a frontend engineer and have not written serious frontend code in a while, so coming up to speed on how things are done now did not feel like something I wanted to do. The architecture and organization of the project were pretty clear in my head, though.

Then this week, with a recital coming up on Sunday, I had two large things I wanted to do:
- I wanted to share all the supertitles I've made in the past so other people could benefit from my work, but realized they would be useless because of the slide numbering issue.
- I'm singing a set I've done before and have supertitles for and wanted to reuse them, but couldn't.

So this was my impetus for actually getting this done. And with little time or programming motivation, my spouse suggested using Claude for the whole project. I've used Claude a little here and there, but never to write me something from whole cloth. I didn't think it would work, to be honest, but thought it was worth a try.

## The authoring saga

I got most of this done in a (long) day. I prompted Claude to write code the same way I would approach the problem if I were writing it, which is not necessarily the best way to do it, because it turns out Claude is not very good at removing code or refactoring. But I'm getting ahead of myself.

### Beginnings: the PDF annotator

I started by having Claude write me a tool to load a PDF, annotate it, and export the annotations. That worked surprisingly well. It made some reasonable (albeit very programmer-y) UI decisions and the code worked reasonably well out of the gate. I initially had in mind that I would link annotations to slides by a unique ID, so I asked Claude to attach a unique ID to each annotation, but not display it in the output. This was a decision I would come to regret later. 

After that was all done, maybe an hour or two total, I had Claude write a Python script to take my previously annotated score for the song cycle I'd already sung (with added cue numbers), remove the cue numbers, and generate an annotation data file instead. It took a bit of doing but that worked. I was very optimistic by that point.