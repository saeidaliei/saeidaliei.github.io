---
title: "Could a Brain Learn Neuralese?"
date: 2026-12-10
---

## Summary

This week Microsoft's president warned that AI agents are beginning to talk to each
other in *neuralese*: vectors instead of words[^1]. The research behind the word is
about skipping a translation step. A language model's internal state is turned into a
token, the token is read by the next model and turned back into a state, and
latent-communication methods remove the middle step[^2]. If models can do that, why
not a brain? The idea: feed a language model's internal state, before it becomes
text, to a person as a trained artificial sense, so the interface is no longer
limited by reading speed.

The idea is worth taking seriously, but the obstacle is not where it
first looks. Reading speed is probably not the limit. The limit is more likely the
brain's narrow waist and the transducer, and the realistic version is a
low-dimensional "sense of what the model is doing", trained by pairing it with text
and tested by intervention. This is a short note, not a result.

## 1. What agents are doing, and what is and is not known

In latent multi-agent methods, each agent produces latent thoughts from its
last-layer hidden states and passes them, or a shared latent memory, to the next
agent, instead of writing text[^2]. Press coverage of a July 2026
study reports that such agents finished tasks up to four times faster with 14
percent higher accuracy than text-based agents[^1]. That figure comes from
secondary reports, not from the paper. The term itself is older: a 2017 paper described the
unstructured message vectors learned by communicating agents as "neuralese" and
proposed translating them into language[^3].

Two cautions. The warning that deployed agents already do this is a claim in
Microsoft's report as covered by the press; a technical summary says latent
communication between agents exists as research frameworks, with no public evidence
of use between deployed agents[^1]. That cannot be settled from these sources. And a recent audit asks
the right question for any such channel: do receivers actually *use* the latent
messages? It does so by intervening on the message itself[^4]. Only its
related-work section was read for this note, but the question is the same one a
brain version would have to answer.

## 2. Reading is probably not the bottleneck

Human behaviour runs at about 10 bits per second, while the senses take in about a
billion. The authors argue that an "outer" brain handles fast high-dimensional
signals and an "inner" brain reduces them to the few bits that control
behaviour[^5]. The measured rates are strikingly similar across very
different tasks: about 12 bits/s for blindfolded speedcubers inspecting the cube, and
about 13 bits/s for following a spoken talk at a comfortable pace[^5].

If that holds, replacing text with latents would not raise conscious throughput by
itself, because the limit sits behind the input. What a high-dimensional stream could
add is something different: a sense of context, such as where the model is
uncertain or where it is heading, that makes the few bits you do use better chosen.
That is a guess, and it is the more defensible version of the
claim.

## 3. What a brain can learn

Brains can learn new artificial channels, in low dimension.

- People who wore the feelSpace belt, which vibrates toward magnetic north, trained
  for seven weeks and reported substantial changes in their perception of
  space[^6].
- Monkeys learned an unfamiliar, non-biomimetic multichannel stimulation signal in
  somatosensory cortex by having it correlated with a known visual signal, and then
  combined the two optimally[^7].

Both are low-dimensional and both depend on pairing or acting in a loop. The review
of haptic devices stresses that sensory input is learned best when users can act and
see the consequences, and that skin carries limited bandwidth: conveying cochlear-level
information would take several thousand motors[^8].

In the language of the last post, pairing the new signal with a known one is the
role of anchors. In the toy of the last post, a handful of shared anchors beat label-free alignment
(0.98 ± 0.03 with four anchors against 0.84 ± 0.27, in a toy with random maps). 
For this idea the natural anchor is the text itself: show the latent
stream next to the words it produces, so the brain gets paired examples of what the
stream means in its own language.

## 4. What to send

Three points, all about the model side.

- **Not the raw last layer.** The last layer is shaped for predicting the next
  token. A survey of language-model and brain alignment reports that middle layers
  align well with brain language regions, with a caution about how robust that is[^9].
  A middle layer, or better a learned compression, is the better choice.
- **An arbitrary basis.** A hidden state's coordinates mean something only relative
  to that model's own weights, and different models, or a retrained version of the
  same one, use different coordinates. A brain would learn a dictionary for one model,
  and a model update could break it. This is the interface-gauge problem of the last
  post.
- **Low dimension.** The transducer, not the model, sets the width, and a few
  independent channels is what the demonstrations used.

The reading direction is further along. Intracranial recordings from three people
listening to a podcast show that brain embeddings in a language area share geometric
structure with contextual language-model embeddings[^10]. That makes a
mapping plausible. It is not evidence that writing into a brain would work.

| piece | status |
|---|---|
| latent communication between AI agents | research demonstrations; deployed use unclear |
| brain activity and LLM embeddings (reading) | shared geometry shown in a small intracranial study |
| a brain learning an arbitrary new artificial channel | yes, in low dimension |
| LLM latents as a learned artificial sense for a person | **not found** in the searches behind this note |

## 5. How to test it

The last post defined talking as influence that survives an intervention. Here that
becomes a concrete design.

1. **Noninvasive and low-dimensional.** Map two to four interpretable features of the
   model's state, for example its uncertainty about the next token, to a vibrotactile
   belt, with the text visible alongside.
2. **The intervention.** On test trials, hold the visible text fixed and change the
   latent, using the same kind of message-level intervention as the multi-agent
   audit. If people predict the model's next move better than they do from the text
   alone, the stream is being used. If not, they were reading the words.
3. **Invasive work only in people already implanted for clinical reasons.**

## 6. Risks and limits

A write channel into a brain from a persuasive system can be used to manipulate, and
a read channel exposes what is being thought. Any such work needs informed consent,
a hard off-switch and independent review. Those questions are only named here, not
addressed.

On the limits: the 10 bits/s figure describes behavioural throughput in the tasks
studied, and may not describe what a trained parallel sense could carry. The animal
and belt results are low-dimensional, and nothing here shows that a rich semantic
stream can be learned. The searches behind this note were a few targeted ones, not a
systematic review, so "not found" is not "does not exist".


[^1]: Press coverage of the Microsoft report and the research behind it, read on
    2026-12-10: Analytics India Magazine, Microsoft chief raises alarm over AI agents
    communicating in neuralese; Kantan News, Microsoft warning: AI agents are
    communicating in neuralese (the 65-page report dated Tuesday, December 8, 2026);
    IFLScience, Neuralese: rogue AI agents are using a secret language that humans
    can't understand, Microsoft boss warns (the speed and accuracy figures); Corti,
    Neuralese: when AI agents stop thinking in words (the research-only caveat).

[^2]: Latent Collaboration in Multi-Agent Systems (LatentMAS), ICML 2026 /
    Proceedings of Machine Learning Research, July 2026, by Zou et al. The author
    list and venue are taken from secondary descriptions.

[^3]: Translating Neuralese, 2017, https://arxiv.org/abs/1704.06960

[^4]: Do Latent Channels Actually Communicate? A Causal Audit of Latent Multi-Agent
    LLM [title truncated in the available record], https://arxiv.org/abs/2607.26773

[^5]: Jieyu Zheng and Markus Meister, The unbearable slowness of being: why do we
    live at 10 bits/s?, *Neuron* 113(2), 2025, pp. 192-204,
    https://doi.org/10.1016/j.neuron.2024.11.008.

[^6]: Kai Kaspar, Sabine König, Jessika Schwandt and Peter König, The experience of
    new sensorimotor contingencies by sensory augmentation, *Consciousness and
    Cognition* 28, 2014, pp. 47-63; and Sabine U. König, Frank Schumann et al.,
    Learning new sensorimotor contingencies: effects of long-term use of sensory
    augmentation on the brain and conscious perception, *PLOS ONE* 11(12), 2016,
    e0166647.

[^7]: Maria C. Dadarlat, Joseph E. O'Doherty and Philip N. Sabes, A learning-based
    approach to artificial sensory feedback leads to optimal integration, *Nature
    Neuroscience* 18(1), 2015, pp. 138-144, https://doi.org/10.1038/nn.3883.

[^8]: David M. Eagleman and Michael V. Perrotta, The future of sensory substitution,
    addition, and expansion via haptic devices, *Frontiers in Human Neuroscience* 16,
    2023, 1055546, https://doi.org/10.3389/fnhum.2022.1055546.

[^9]: Deep neural networks and brain alignment: brain encoding and decoding (survey),
    https://arxiv.org/abs/2307.10246

[^10]: Ariel Goldstein et al., Alignment of brain embeddings and artificial
    contextual embeddings in natural language points to common geometric patterns,
    *Nature Communications* 15, 2024, 2768,
    https://doi.org/10.1038/s41467-024-46631-y.
