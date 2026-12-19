# Reflection — LLM Final Project

**Student Name:** Sameer Patel
**GitHub Username:** SBpatel17
**Repository:** https://github.com/SBpatel17ai-programming
**Semester:** [Fall/2026]

---

## Instructions

This reflection is the capstone of the entire course. It is worth 15% of your final project grade.

Before you begin writing, re-read the grading criteria:

| Criterion | Weight |
|-----------|--------|
| Addresses all four prompts thoroughly | 40% |
| Shows genuine synthesis (connects concepts, doesn't just restate) | 30% |
| Specific references to your own mission work | 20% |
| Writing quality (clear, organized, proofread) | 10% |

**Length:** 600–1,000 words total (approximately 150–250 words per prompt).

**Format:** Complete prose. No bullet points. No one-sentence answers.

**Honesty requirement:** If your honest answer to any prompt is "I don't think I learned anything here," write that—and then explain why. A thoughtful honest answer earns more credit than a polished non-answer.

---

## Prompt 1: The Black Box, Opened

In Lab 2, you built a Campus Resource Assistant where Gemini decided when to call a tool. At the time, that decision was a black box. Now you've built the internals of a language model yourself.

**Explain, in your own words, what was actually happening inside Gemini when it decided to call `get_campus_resource_info`.**

Which parts of the model you just built correspond to which parts of that decision-making process? Be specific about tokens, embeddings, attention, and next-token prediction.

### My Response

In Lab 2, when I asked my assistant "Is the library open Saturday?", the Events panel showed Gemini calling get_campus_resource_info with "library". I now know it was really just predicting what text should come next. Google's Agent Development Kit (ADK) handed Gemini my function's name and description, my instructions and the question as one block of text. Gemini broke that text tokens and turned each into a number, like my Mission 02 tokenizer did with characters. Each number then became an embedding, a list of values capturing what that piece tends to mean and where it sits like we did in Mission 04. Attention then let the model look back over everything and focus on what mattered. In Mission 05 I saw one attention head pick out important earlier characters, Gemini does this on a huge scale, so "library" in the question connects to my tool description about campus services. That is also how "Where can I get help with my essay?" could be matched to the tutoring center. Gemini then did what my Mission 07 model does, it predicted the most likely next words, which happened to be a request to use the tool instead of a normal answer. Gemini never ran the tool itself the ADK ran my Python code and passed the result back as more text. This also shows why real data matters a model just predicts something that sounds right, which is how hallucinations happen.

---

## Prompt 2: From One Dataset to Another

The lerabyte video trained on Grimm's Fairy Tales. You trained on Tiny Shakespeare. The code transferred; the results differed.

**What does this teach you about the difference between understanding a principle and memorizing a procedure?**

Give one concrete moment from your missions where you had to apply a concept rather than copy a step.

### My Response

The simplest comparison is that memorizing a procedure is like knowing a few phrases in a different language, while understanding the principle is like being fluent in it. You may be able to ask where a hotel is, but if the conversation needs to go deeper, you will not be able to keep up. In this project the code was very similar to the video's, but the outputs were different. My Tiny Shakespeare vocabulary had 65 characters, and my loss values and generated text looked nothing like the Grimm's Fairy Tales results. If I had only memorized the procedure, it would have been very hard to tell whether my results were correct or broken. Understanding what should happen let me judge my own results and answer the mission questions. For example, in Mission 4, when I swapped the causal matrix for the identity matrix, the shape checkpoint printed exactly the same output for both, and at first I thought the experiment had failed. Once I understood that the matrix only changes which positions get blended together, not the size of anything, I knew the shapes had to match and that the real difference would show up in the loss and the generated text. 

---

## Prompt 3: AI Code, Revisited

In Lab 4, we discussed SlopCodeBench and the idea that AI-generated code erodes and becomes verbose. You've now worked through seven missions of transformer code—some of which you may have written yourself, or prompted an AI to write.

**Reflect on the code quality of what you built.**

Did you notice any "erosion" or verbosity in the code you worked with? Where would a developer's understanding have caught a problem that a test runner might miss? What does this tell you about the relationship between understanding code and trusting it?

### My Response

I am unfortunately not very comfortable in Python, so I needed to rely on AI to debug the places where the lab's code did not work in the Colab environment. The Gemini explanations of errors were very helpful because they not only fixed the problem but explained what went wrong. I was not able to spot extra verbosity or erosion myself, because I mostly used the provided code and do not yet have enough experience to judge when code is longer than it needs to be. An experienced developer could probably have completed the missions with fewer cells and more condensed code, and could have fixed the errors without help. The missions did show me where understanding matters more than tests, as an example in Mission 5, the attention head with no mask ran without errors and reached a lower loss, but it was cheating by looking at the next character, and its generated text was worse. A test runner would have passed both, and only understanding what the code should do reveals the problem, which I would not have been able to do without assistance. This also applies to my own debugging, every fix Gemini gave me was AI-written code, and I only trusted it because the explanation made sense to me. That taught me that passing tests proves code runs, not that it is right, and I can only trust code as far as I understand it.

---

## Prompt 4: The Honest Limitation

Your trained model is not ChatGPT. It can't follow instructions. It can't hold a conversation. It generates Shakespeare-ish text that drifts into nonsense.

**Why is it still valuable to build something this small and limited?**

What did you learn that you could not have learned from using Gemini's API? Be honest—if the answer is "nothing," explain why.

### My Response

It is valuable to build something this small and limited because it helped me understand the "magic" behind how LLMs work. Before this course I knew that AI could hallucinate, but I never knew why. Now I understand that a language model always predicts the most likely next piece of text, so it will produce something that sounds right whether or not it is true. The closest analogy is having blueprints before building a house. It is important to understand the basics of a technology before you can start to build on it. Building my own model let me see things the Gemini API hides. I watched the loss drop from 4.36 to about 2.00 as the output went from random symbols to lines with real words and speaker names. I saw that temperature is not a creativity setting but a number that changes how risky the predictions are, with 0.5 repeating "the the" and 1.3 inventing words. Still, if I had only used the API, the inner workings would still feel like magic instead of a system that predicts text one piece at a time.

---

## Final Review Checklist

Before submitting, confirm:

- [ ] All four prompts addressed
- [ ] Total length is 600–1,000 words
- [ ] Written in complete prose (no bullet points)
- [ ] References specific moments from my missions
- [ ] Connects to earlier labs (especially Lab 2 and Lab 4)
- [ ] Proofread for clarity and correctness
- [ ] This file is committed and pushed to GitHub
- [ ] No secrets or tokens appear anywhere in this file

---

## The Question Behind the Reflection

The missions proved you could build a language model. This reflection proves something harder: that you understood what you built and why it matters.

Take the time to do it well.
