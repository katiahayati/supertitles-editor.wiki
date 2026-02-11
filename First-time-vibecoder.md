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

I started by having Claude write me a tool to load a PDF, annotate it, and export the annotations. That worked surprisingly well. It made some reasonable (albeit very programmer-y) UI decisions and the code worked reasonably well out of the gate. I initially had in mind that I would link annotations to slides by a unique ID, so I asked Claude to attach a unique ID to each annotation, but not display it in the output. This was a decision I would come to regret later. I also asked Claude to make me a paginated view AND a continuous view, with a button to toggle between them. I am foreshadowing here.

Anyway, it all worked fine. I did have to tell Claude how to store and represent the data. I didn't give it a lot of detail, but suggested keeping a json file of annotations separately from the PDF. Claude did a reasonable job with this.

After that was all done, maybe an hour or two total, I had Claude write a Python script to take my previously annotated score for the song cycle I'd already sung (with added cue numbers), remove the cue numbers, and generate an annotation data file instead. It took a bit of doing but that worked. I was very optimistic by that point.

### A willing servant: the slides editor

Emboldened, I thought "let's write a basic slides editor". First I asked Claude to just do that. It was... basic. Then I asked it to "use Reveal.js", and it had to figure out what I meant by that. But it dutifully rewrote the slide exporter to generate Reveal.js presentations, which was very nice. I still had the problem, though, that the editor was not very usable. So I asked Claude to "use slidev". It cheerfully scrapped all the reveal stuff and "used slidev", but kept the basic editor. This is where I learned about skills, because the slidev team have a published set of skills for Claude to learn about the tool. So I taught Claude about slidev and asked it to use the included editor. Claude cheerfully complied, without once grousing that I had it build an editor I was now scrapping. It turned out the slidev editor was too heavyweight for my purposes. So I asked Claude to scrap slidev and go back to reveal.

This is the point where a human dev would have murdered me, but Claude whizzed and hummed and scrapped its work again, all in a few minutes. This is where I started feeling the strain of the methodology though. On the one hand I was a god emperor and enjoyed it; on the other hand, it turns out that Claude is not very good at cleanly removing code, and it reinvented its own wheel with reveal instead of just restoring from an earlier commit. I started thinking of Claude as an overeager junior developer that had to be supervised a bit more closely than I thought.

### Straining at the seams: the supertitles manager

This is where I started enjoying myself a lot less: the part of the project where we linked the presentation with the annotated PDF. It didn't seem conceptually all that different to me, but Claude started adding a ton of bugs with every prompt. Most of my interactions became of the form: 

```
me: there are three scrollbars and I want none.
Claude: **bzt bzt** okay! Scrollbars should be gone!!
me: there's still three
Claude: **bzt bzt** oh I see! blah blah blah okay try it now!
me: now there are two. I want zero.
```

Rinse and repeat for a few rounds. 

It also gave me insight on how the one non-technical founder I worked with probably viewed my friend and me, his "programming grunts". He probably resented our explanations of what we were doing just as much as I was starting to resent Claude's, when all I wanted was for it to fix the damn bug. And he probably resented us for not being the willing worker Claude was, sycophantically eager to scrap what it had just spent half an hour doing.

Somewhere in the long hours I spent on this I also decided I didn't want the continuous PDF view anymore. Claude made a huge mess taking it out. It actually refused (!) initially to take out the dead code, and I had to insist. It complained that it was "really tedious" (!!!!). It finally said "there are just a few untouched pieces left", and I wish I had pushed more, because the next few hours literally every weird bug had to do with dead continuous-page code.

Also somewhere in here was my first credit refill. This is where it hit me that I was spending real money on this. Now every time Claude introduced a bug I started thinking "why am I paying you for this" (which is also, I'm sure, a thought that crossed the non-technical founder's mind often). The money aspect really started to taint how I viewed every interaction.

### The end in sight: the recital manager

Finally it was time to put it all together: arranging supertitle sets into a recital. It was later in the evening by this point and my brain felt like it was leaking out of my eyes. It was getting really stressful. Every addition brought obscure, seemingly completely unrelated bugs, and the test suite I had asked for failed to catch any of them. I had to do complete testing every single time I asked for any minor change, and stuff would keep breaking in baroque ways. 

Finally everything worked, but the UI was so programmer-y I was pretty sure no one but me would ever use the app. I asked Claude to fix the UI and make it more Google Docs-y. It made some very reasonable decisions without my spelling out everything, but boy was everything super buggy and brittle for a while.

More credit refills and more bitterness. Finally though, the whole thing worked end to end, with some "infelicities", There was also something that smelled like a serious bug, but that I could get around, but I called it done for the night.

### The next morning cleanup

For the conclusion of the saga I decided to record a demo video of the end to end usage of the tool. That predictably uncovered some bugs, which I had to do one last credit refill to fix. And wouldn't you know it, the CI workflow Claude added fails in github every single time, even after it told me (twice) it was fixed now. 

Low on credits, I told it to just take it out.

## To conclude

I am pleasantly surprised I ended up with something that actually works, is actually useful, and got done in a day. The process was expensive (I think I spent around $60-70, it's hard to know because I don't know how many credits I started with) and uniquely stressful. As the day wore on it felt less and less like I was talking to a magician and more and more like I was talking to a dangerously semi-competent, extremely junior engineer. 

If I'm completely honest, I'll be doing it again. I regularly think "Wouldn't it be great if I had this one simple app for my phone that would just..." and then don't make the app because I don't want to take the time to figure out Android development. I think that being an experienced developer who doesn't know anything about a particular domain and doesn't want to learn is a very nice use case for AI. I know enough to prevent it from completely going off the rails, and it knows all the nitty-gritty I don't. 

My 9 year old asked me at dinner "Can I make myself an app with AI???!!!!" and honestly -- I don't know! It's not clear to me what skills are needed to do this successfully. I'm reasonably certain that if I had just described the whole app in one go and expected Claude to just write it it would not have gone well. But beyond breaking up the problem into chunks, and catching obvious design disasters, did I actually use any of my experience? I'm not sure, and I actually would love to run a test where my kid tells me what to prompt and I do it.

But first I'll have to refill the credits.

