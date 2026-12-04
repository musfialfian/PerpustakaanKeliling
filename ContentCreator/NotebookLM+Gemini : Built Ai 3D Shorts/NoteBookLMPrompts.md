# **Notebook Master Prompts** 

Gemini Skills + NotebookLM: 30-second science video workflow 

Three notebooks feed two Skills. Paste each prompt exactly as written. Text in [brackets] is the part you fill in. 

## **Quick reference** 

|**Notebook**|**Sources to add**|**When to run**|
|---|---|---|
|1. Hooks and Script<br>Patterns|10 to 15 top videos from one channel (links),<br>plus 3 to 4 short-video hook guides|Once. Save the output.|
|2. Prompt Techniques|Official Google docs only: Nano Banana,<br>Gemini Omni, Veo, Flow help pages|Once. Save the output.|
|3. Fact Vault|Fast Research sources for the current topic|Every video. Clear<br>sources and chat first.|



## **Notebook 1: Hooks and Script Patterns** 

**Sources:** 10 to 15 top videos from one channel in the same format (YouTube links), plus 3 to 4 documents on short-video hooks. 

**Run:** once, in the notebook chat. Save the output. 

```
You are a short-form video script analyst. Use ONLY the sources in this
notebook.
```

```
Give me a Pattern Brief for 30-second vertical science explainers. Study
structure, never wording: do not quote or reuse phrases from the videos.
```

```
Output exactly these sections, 350 words max in total:
```

```
1. Hook types (top 4): name, a fill-in-the-blank formula, when to use it,
how many seconds it lasts.
```

`2. 30-second pacing map: what happens in each of five 6-second beats, words per beat, where the main fact lands and where the twist lands.` 

```
3. Retention techniques (top 5): what keeps viewers watching and at what
point it is used.
```

`4. Ending patterns (top 3): how the final line creates a replay or a comment.` 

`5. Voice and tone: sentence length, person (I/you/we), energy, words to avoid.` 

```
6. Patterns that appear in most of the videos.
```

```
If the sources do not show something, write "not shown in sources" instead
of guessing.
```

tooldrop  ·  Notebook master prompts  ·  Page 1 

- Use one channel only, so the hook style stays consistent. 

- The prompt studies structure, never wording. Do not reuse phrases from those videos. 

## **Notebook 2: Prompt Techniques** 

**Sources:** official documentation only. Google prompting guides for Nano Banana (images), Gemini Omni and Veo (video), plus the Flow help pages. 

**Run:** once. Save the output. 

```
You are a prompting-technique analyst. Use ONLY the official documentation
in this notebook.
```

```
Give me a Prompt Rules Brief for making stylized 3D, character-free,
vertical 9:16 scenes in Google Flow: images first, then 6-second image-to-
video clips with simple motion. 400 words max.
```

```
Sections:
```

```
1. Image prompt formula: the order of elements the docs recommend
(subject, setting, style, lighting, camera, composition), one line each.
2. Consistent look across scenes: what the docs say about style wording,
reference images and repeating style text.
```

```
3. Video prompt formula for animating an existing image: the motion and
camera terms the docs list, how to describe one simple move, and clip
length limits.
```

```
4. What to avoid: anything the docs say causes artifacts or failures.
5. Starter templates: one image prompt template and one video prompt
template, with [brackets] for the parts to fill.
```

```
Mark anything the docs do not state as "not in docs". Do not add advice
from outside the sources.
```

- Skip third-party blogs, so every rule comes from the docs. 

## **Notebook 3: Fact Vault (every video)** 

### **Step 1: Research box** 

Fill in the two brackets, then run Fast Research with the source set to Web. 

```
TOPIC: [type your topic]
AUDIENCE: [for example: curious teens and adults]
```

```
Find reputable sources: NASA, NOAA, NIH, WHO, universities, museums, peer-
reviewed research. I need verified facts with exact numbers, how it works,
and what it looks like.
```

tooldrop  ·  Notebook master prompts  ·  Page 2 

### **Step 2: Chat prompt** 

Import the sources you want (and the report if you like), fill in the same two brackets, then run this in the notebook chat. 

```
TOPIC: [same topic]
AUDIENCE: [same audience]
```

```
Use ONLY the sources in this notebook. If a research report is included,
use a claim from it only if an original source in the notebook supports
it; otherwise label it "report-only".
```

```
Give me Research Notes for a 30-second explainer. 350 words max. Sections:
1. Key facts (5 to 7): each with the exact number and unit, and the source
name in brackets.
```

`2. The most surprising fact, and why it surprises people.` 

```
3. How it works, in one or two plain sentences.
```

`4. One simple comparison that is accurate (label it "analogy").` 

`5. What it looks like: colors, shapes, scale and setting, for a characterfree 3D visual.` 

```
6. A common misconception and the correction.
```

```
7. Conflicts or gaps: anything the sources disagree on or do not confirm.
No medical, legal or financial advice. Write for the audience above. Do
not fill gaps from memory.
```

### **Before each new topic** 

- Delete the previous sources. 

- Clear the chat. 

- Run Step 1, import the sources, then run Step 2. 

- Copy the Research Notes and paste them, with the topic, into the Script Writer Skill. 

**Remember:** fact-check before publishing and keep the source names in your video description. 

tooldrop  ·  Notebook master prompts  ·  Page 3 

