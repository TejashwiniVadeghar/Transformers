# Transformers
A key aspect of the Transformer architecture is Attention. When predicting the next word, not every word in a sentence is equally important; words like “France” and “capital” in the sentence “The capital of France is …” carry the most meaning.

There are 3 types of transformers:

1. Encoders
An encoder-based Transformer takes text (or other data) as input and outputs a dense representation (or embedding) of that text.
Example: BERT from Google
Use Cases: Text classification, semantic search, Named Entity Recognition
Typical Size: Millions of parameters

2. Decoders
A decoder-based Transformer focuses on generating new tokens to complete a sequence, one token at a time.
Example: Llama from Meta
Use Cases: Text generation, chatbots, code generation
Typical Size: Billions (in the US sense, i.e., 10^9) of parameters

3. Seq2Seq (Encoder–Decoder)
A sequence-to-sequence Transformer combines an encoder and a decoder. The encoder first processes the input sequence into a context representation, then the decoder generates an output sequence.
Example: T5, BART
Use Cases: Translation, Summarization, Paraphrasing
Typical Size: Millions of parameters
Although Large Language Models come in various forms, LLMs are typically decoder-based models with billions of parameters.


# How are LLMs trained?
LLMs are trained on large datasets of text, where they learn to predict the next word in a sequence through a self-supervised or masked language modeling objective.

From this unsupervised learning, the model learns the structure of the language and underlying patterns in text, allowing the model to generalize to unseen data.

After this initial pre-training, LLMs can be fine-tuned on a supervised learning objective to perform specific tasks. For example, some models are trained for conversational structures or tool usage, while others focus on classification or code generation.

# LLM is the brain of the Agent.

# As agents become more capable
As agents become more capable it can be tempting to imagine responsibility shifts to the system. It does not. Agentic systems may execute work, but humans remain accountable for outcomes and for the controls that govern execution.

# Practical review rubric for agent PRs
When you review an agent PR, check:

Intent: Is there a clear goal and a visible plan?

Scope: Are the files changed aligned with the plan?

Evidence: Do required checks pass? Are logs/artifacts available if needed?

Ownership: Did the CODEOWNERS review sensitive areas (when configured)?

Policy: Does it comply with rulesets/branch rules/environments (when configured)?

Fallback: Is rollback or escalation clear for high-risk changes?

# A well-supervised agent contribution is:

Understandable (clear goal and plan)

Bounded (scoped changeset, least privilege)

Reviewable (right owners involved, evidence present)

Policy-compliant (rulesets/branch rules/environments respected)

Reconstructable (audit trail supports post-hoc analysis)

