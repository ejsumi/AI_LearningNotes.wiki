# Tokens

In the context of Large Language Models (LLMs), tokens are the basic units of text that the model reads and processes. They are not the same as words—a token can be:

* A word (e.g., "apple"),

* Part of a word (e.g., "ap" and "ple"),

* Punctuation (e.g., ".", ","),

* Or even a whitespace character.

## Key Facts About Tokens

* Most English words are 1-2 tokens
* A token generally represents about 4 characters in English text
* 1,000 tokens ≈ 750 words ≈ 3,000 characters
* Tokens are determined by the model's "tokenizer" which splits text in a specific way

## Why Tokens Matter

* Context Window: The maximum number of tokens an LLM can process at once defines its context window. It includes both input and output text
* Cost: API usage of LLMs is typically priced per token
* Processing Speed: More tokens mean more processing time
* Memory Usage: Each token requires computational resources to process

# Context Window
The context window is the maximum amount of text (measured in tokens) that an LLM can consider when generating a response. It includes both the input (prompts, questions, documents) and the model's output.

The context window essentially represents the "attention span" of the LLM - everything it can consider at once when generating its response.

## Key Characteristics of Context Windows

* Size Limitations: Measured in tokens - from thousands to hundreds of thousands depending on the model 
* Memory Function: Acts as the model's "working memory" for the conversation
* Information Retention: Everything within the window is accessible to the model for reasoning and response generation
* Sequential Processing: The model processes the context from beginning to end, with each token informed by previous ones
* Recency Bias: Models often pay more attention to information later in the context (closer to where they're generating)
* Token Consumption: Both inputs and outputs count toward the token limit

## Practical Aspects

* Longer context windows allow for more comprehensive document analysis, complex reasoning chains, and extended conversations
* When the context fills up, older information must be removed to make room for new content
* Strategic prompt design helps maximize effective use of the context window

