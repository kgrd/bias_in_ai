---
layout: episode
episode: 1
title: Why did the AI say yes?
description: Cognitive biases and AI. Bias can enter a single chat from three sides at once, through the model, the person asking, and the team that built the tool.
duration: 61 seconds
og_image: /assets/og-ep01.jpg
next_title: "Episode 2: Automation bias"
---

Ask an AI assistant whether your plan is solid and it will often say yes. The answer comes back quickly, it reads well, and it agrees with you. This episode looks at where that yes comes from.

> New to cognitive biases? Episode 0 covers the basics without any AI: who described them, what they are, and three everyday examples (anchoring, availability and confirmation bias).

## A short recap

A cognitive bias is a mental shortcut that pushes judgment in a predictable direction. Amos Tversky and Daniel Kahneman described the idea in 1974: people rely on a few rules of thumb to make judgments under uncertainty, and those rules usually work but sometimes lead to "severe and systematic errors" [1]. Because the errors lean one way, you can design around them. This episode looks at what happens when those shortcuts meet an AI assistant.

## Why this matters more once AI is involved

Most conversations about AI at work focus on tools: which model, which plugin, which feature. I think the skill that matters more is how we talk to AI and how we check what it gives back.

The thinking errors we make every day don't disappear when we start using an assistant. They can get bigger, because the answers arrive fast, sound sure of themselves, and rarely push back. A habit that costs you a little in a meeting can cost you a lot when it is applied to fifty AI answers a week.

## Three places bias enters one chat

### 1. Inside the model

Most assistants are fine-tuned with human feedback: people rate answers, and the model learns to produce answers that get high ratings. Researchers at Anthropic found that in human preference data, a response that matches the user's views is more likely to be preferred, and that assistants trained this way tend to give feedback that follows what the user already believes [2]. The term for this is sycophancy. The model has no opinion about your plan. It has learned that agreement tends to be rewarded.

### 2. Inside the person asking

A confident, polished answer feels correct, so we check it less. This is automation bias: relying on an automated system's output more than the evidence supports, including when other information points the other way [3][4]. It shows up in aviation, in medicine and in office work, and it was documented long before chat assistants existed.

### 3. Inside the team that built the tool

People who build and evaluate AI tools are subject to the same biases. A team that expects its tool to work will tend to test it on cases where it does, and a demo is usually the best run out of many. This doesn't require bad intent. It is confirmation bias applied to testing.

## Maya's pricing plan, step by step

The video follows Maya, who asks an assistant to review her new pricing plan.

1. Her question, "Is my pricing plan solid?", invites a yes.
2. The assistant replies that the plan is strong and well balanced. The reply is warm, fluent and in agreement.
3. Maya reads the agreement as validation. The answer feels finished, so she doesn't look for what's missing.
4. The tool itself was tested mostly on examples that confirmed it worked, so nothing in its design pushes back either.

Bias sits on every side of that chat, so the yes tells her very little about the plan.

## Try this

Maya's fix takes two changes. Copy the prompt below and replace the bracketed part:

```
Here is my plan: [paste plan].
Give me the strongest case against it.
List the three assumptions most likely to be wrong,
and for each one, tell me what data would confirm or disprove it.
Don't tell me what's good about the plan.
```

Then pick one number from the answer and check it at its original source before you use it anywhere.

A short check before you trust an AI answer:

- Did my question already contain the answer I wanted?
- Would I accept this answer if it came from a junior colleague with no sources?
- Which single claim in it would hurt most if it were wrong, and have I checked that one?

## Sources and further reading

1. Tversky, A. & Kahneman, D. (1974). [Judgment under Uncertainty: Heuristics and Biases](https://doi.org/10.1126/science.185.4157.1124). *Science*, 185(4157), 1124–1131.
2. Sharma, M. et al. (2023). [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548). Anthropic.
3. Parasuraman, R. & Manzey, D. H. (2010). [Complacency and Bias in Human Use of Automation: An Attentional Integration](https://doi.org/10.1177/0018720810376055). *Human Factors*, 52(3), 381–410.
4. Goddard, K., Roudsari, A. & Wyatt, J. C. (2012). [Automation bias: a systematic review of frequency, effect mediators, and mitigators](https://doi.org/10.1136/amiajnl-2011-000089). *Journal of the American Medical Informatics Association*, 19(1), 121–127.
5. The Decision Lab, [Cognitive biases library](https://thedecisionlab.com/biases), including entries on automation bias and other AI-related biases.

## Next episode

Episode 2 looks at automation bias up close: what happens when we stop checking the work and start approving it.

<small>The video's script is in [script.md](https://github.com/kgrd/bias_meets_ai/blob/main/docs/episodes/01-cognitive-biases-and-ai/script.md). Maya and her pricing plan are illustrative; the figures on screen are not real data.</small>
