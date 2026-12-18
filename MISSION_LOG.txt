# Mission Log — LLM Final Project

**Student Name:** Sameer Patel
**GitHub Username:** SBpatel17
**Repository:** https://github.com/SBpatel17/ai-programming
**Semester:** [Fall/2026]

---

## How to Use This Log

Complete one section per mission **immediately after finishing that mission.** Do not wait until the end to fill everything in.

For each mission, you must provide:

1. **Checkpoint evidence** — screenshot or copied output proving the checkpoint passed
2. **Experiment documentation** — what you changed, what you expected, what actually happened, and your interpretation
3. **Answers to the three comprehension questions** — in your own words

**Reminder:** Commit and push this file to GitHub after every mission. Colab's filesystem is temporary.

---

## Mission 01 · Find the Signal

**Date completed:** 12/17/2026
**Checkpoint passed:** Yes

### Checkpoint Evidence
Mission 1 passed.


### Experiment

**What I changed:**
The sample size from 0 50 and 90 percent of the text

**What I expected:**
plain output

**What actually happened:**
'First Citizen:\nBefore we proceed any further, hear me speak.\n\nAll:\nSpeak, speak.\n\nFirst Citizen:\nYou are all resolved ra'

" flattering truth of sleep,\nMy dreams presage some joyful news at hand:\nMy bosom's lord sits lightly in his throne;\nAnd "

'?\n\nGREMIO:\nGood morrow, neighbour Baptista.\n\nBAPTISTA:\nGood morrow, neighbour Gremio.\nGod save you, gentlemen!\n\nPETRUCHI'

it added the formatting and the /n for what I assume are line breaks. some words were cut off and it keep the speaker labels and capitiolization.

**My interpretation:**
It looks like the model wants to learn the layout and structure of the text as a pattern including new lines between speakers and punctuation.

### Comprehension Questions

**1. What is the model's training objective?**
Predict the next token from the one before it.

**2. Which split changes the weights?**
Training

**3. Why keep validation separate?**
To test performance on unseen text. It shows if the moidel is learning patterns or memorizing text.

---

## Mission 02 · Invent an Alphabet

**Date completed:** 12/17/26
**Checkpoint passed:** Yes

### Checkpoint Evidence
'ried\nOf that wide gap, since it is in my'
'ied\nOf that wide gap, since it is in my '
Mission 2 passed.


### Experiment

**What I changed:**
I changed the BLOCK_SIZE to 8 and then 64. I added cells to do this without changing the orginal code. Probably redundant but it let me double check my steps without worry.
I also added a reveret cell and test.

**What I expected:**
by reducing the BLOCK_SIZE I expected less chacters getting encoded and decoded.

**What actually happened:**
8 'with her'
'ith her '
64 "m\nTo raise a spirit in his mistress' cir"
"\nTo raise a spirit in his mistress' circ"
**My interpretation:**
The text each row held changed, but the character shift happened still.

### Comprehension Questions

**1. Why do we use character tokens instead of words or subwords in this project?**
Becuase it lets us work with 65 characters vrs thousands of words

**2. What does it mean if encode → decode changes the phrase?**
It means the tokenizer is loosing information. 

**3. What does BLOCK_SIZE control, and what does BATCH_SIZE control?**
BLOCK_SIZE controls context length and BATCH_SIZE controls how many examples are processed together.

---

## Mission 03 · Make It Speak Badly

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence
[Paste the before/after generation output and loss values here]


### Experiment

**What I changed:**
[Describe training one model for 20 steps and another for 500]

**What I expected:**
[What did you think would differ between the two?]

**What actually happened:**
[Paste both generated outputs]

**My interpretation:**
[Be specific about spelling, spacing, punctuation, and letter combinations. "It got better" is not enough.]

### Comprehension Questions

**1. Why build a bigram model first when we know it will be bad?**
[Your answer]

**2. What are logits?**
[Your answer]

**3. What are the five important actions in the training loop?**
[Your answer]

---

## Mission 04 · Give It a Memory

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence

[Paste the shape output here]


### Experiment

**What I changed:**
[Describe replacing the causal matrix with an identity matrix]

**What I expected:**
[What did you think would happen to loss and generation?]

**What actually happened:**
[Paste both results—identity vs. causal]

**My interpretation:**
[Why did the results differ, or not differ? What does this tell you about context?]

### Comprehension Questions

**1. Why is a token ID not enough—why do we need embeddings?**
[Your answer]

**2. Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")**
[Your answer]

**3. What does the lower-triangular matrix enforce?**
[Your answer]

---

## Mission 05 · Teach It What Matters

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence
[Describe your attention map—is it lower triangular? Include screenshot if possible]


### Experiment

**What I changed:**
[Describe removing the causal mask]

**What I expected:**
[What did you think would happen?]

**What actually happened:**
[Describe what the code did and what the map showed]

**My interpretation:**
[Why does a low loss alone not prove that a language-model setup is valid?]

### Comprehension Questions

**1. What are query, key, and value in one sentence each?**
[Your answer]

**2. Why do we scale the dot products by head_size ** -0.5?**
[Your answer]

**3. Why must the mask be applied before softmax?**
[Your answer]

---

## Mission 06 · Assemble the Transformer

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence
[Paste the logits shape, loss value, and parameter count here]


### Experiment

**What I changed:**
[Describe printing parameter counts for one, two, and four layers]

**What I expected:**
[Which parts did you think would grow with depth?]

**What actually happened:**
[Paste the parameter counts for each layer count]

**My interpretation:**
[Which parts grow with depth? Which model will train more slowly and why?]

### Comprehension Questions

**1. Why does one attention head need multiple heads (multi-head attention)?**
[Your answer]

**2. What is the role of the feed-forward layer compared to attention?**
[Your answer]

**3. What is the purpose of residual connections?**
[Your answer]

---

## Mission 07 · Bring It to Life

**Date completed:** [Date]
**Final checkpoint passed:** [Yes / No]

### Final Checkpoint Verification

- [ ] Training and validation losses are finite
- [ ] Both improve during at least part of training
- [ ] The model generates without exceeding the context window
- [ ] Low and high temperatures produce visibly different samples
- [ ] The checkpoint saves successfully
- [ ] I can explain why this is a base model, not a chatbot

### Checkpoint Evidence
[Paste loss values, sample outputs, and temperature comparisons here]

### Final Experiment

**What I did:**
[Describe generating from random weights, trained bigram, and trained Transformer using the same prompt]

**The three outputs:**

**1. Random Transformer weights:**
[Paste output]

**2. Trained bigram model:**
[Paste output]

**3. Trained Transformer:**
[Paste output]


**My comparison:**
[Compare spelling, punctuation, structure, consistency, and repetition across the three stages. What does this three-stage comparison tell the story of?]

### Comprehension Questions

**1. What three questions must training answer? (What proves training worked?)**
[Your answer]

**2. What does temperature change, and what does it not change?**
[Your answer]

**3. Why is this a base model, not a chatbot?**
[Your answer]

---

## Submission Checklist

Before submitting, confirm:

- [ ] All seven mission sections complete
- [ ] Every mission has checkpoint evidence
- [ ] Every mission has a documented experiment with interpretation
- [ ] Every mission has all three questions answered in my own words
- [ ] This file is committed and pushed to GitHub
- [ ] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only run the final cell, you ran a notebook. If you can explain those eight ideas, you built a language model."
>
> — lerabyte, llm-from-scratch


