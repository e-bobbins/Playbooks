# What is an LLM?

An LLM (Large Language Model) reads text and predicts the next piece of text, repeating that prediction until it has produced a full reply. You use one by typing a [prompt](what-is-prompting.md) and reading what it writes back. Knowing how it works helps you judge when to trust the output and when to verify it.

## A mental model

Think of the autocomplete on your phone keyboard, the feature that suggests the next word as you type. An LLM is the same idea scaled up. It has read a vast amount of text, so its guesses are usually sensible, and instead of stopping at one word it keeps going, one piece at a time, until it has written a whole answer. It never looks up an answer. It only guesses the next piece of text from everything it has seen so far.

## How it works

A model reads and writes in units called [tokens](what-is-tokenization.md). A token is roughly word sized, though not exactly a word. When you send a message, the model takes your text plus its own reply so far, predicts one next token, adds it, and runs again. That loop is the only thing it can do without being connected to anything. Everything the model knows lives in a huge set of numbers called [parameters](what-is-training-and-inference.md). [Training](what-is-training-and-inference.md) is the process that sets those numbers by exposing the model to vast amounts of text, images, and other content. Running a trained model to produce output is called [inference](what-is-training-and-inference.md).

### Putting this in real-world use

If you type "The capital of France is", the model predicts "Paris" as the next token, then keeps predicting tokens for whatever follows. It can do this for sentences, code, or explanations.

Because each step is a probability-based prediction rather than a factual lookup, two things happen:

1. **Outputs (responses) can vary**: Giving the exact same prompt twice can produce two different answers, because the model is sampling from likely next tokens rather than pulling from a fixed script.

2. **Confidence does not equal accuracy**: The model is trained to generate text that sounds plausible and helpful, not to verify whether something is objectively true. Because a well-written wrong answer looks just like a well-written right answer, an LLM will state a completely made-up fact with the exact same confident tone as a real one. It is **your job** to make sure that what a model gives you is accurate.

## Common misconceptions

- "It knows facts." It does not store facts like a database. It predicts plausible text, which often matches facts but can also be confidently wrong. Verify important claims yourself.
- "It understands like a person." It has no awareness, goals, or experience. Treat its output as a draft to inspect, not as an authority.
- "It searches the internet." By default it does not. Unless a tool gives it access, it relies only on its training and on text you provide in the conversation. However, in most chat apps with AI, they very often include the ability to search the internet. What's important to remember is that being able to find things on the internet is different from **what the model is trained to know.**
- "It remembers me." It has no memory between separate conversations. Each conversation starts fresh, carrying only what is in the current text. Like internet searches, a lot of apps include memory features that help the model save important details about you or your projects for later. If you tell a model about what you do for class or work, most apps will save those details for the model to remember in later chats. 
- "More is always better." A bigger model is not automatically the right choice for your task. Some models are very large and know a lot, but they often are built for complex reasoning and problem solving. Even though it might be "smarter," for most tasks a bigger model might actually be **worse to use** because it will probably take longer to finish and cost more (takes your usage limits faster) for each task you give it. Match the tool to the job, and judge by results you can check.

## Do this

- https://ehsanx.github.io/next_token/ : Play the next-token prediction game. You guess the next token the model will choose, then compare your guess with the model's choice.
- https://context-lab.com/llm-course/demos/tokenization/ : Paste in a sentence and watch how the tokenizer splits it into tokens. Try unusual spellings, code, or non-English text.

Concrete task: Take a question you already plan to ask an LLM. Ask it, then check the answer against a source you trust, such as a textbook or official documentation. Write down one place where the model's answer differs from the source, and decide whether the difference is a mistake or a gap in your source.

## Where to next

- [What is tokenization?](what-is-tokenization.md)
- [What is a context window?](what-is-a-context-window.md)
- [What is training and inference?](what-is-training-and-inference.md)
