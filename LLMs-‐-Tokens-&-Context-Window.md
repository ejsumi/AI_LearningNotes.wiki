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

## Key Facts of Context Windows

* Measured in tokens (from thousands to hundreds of thousands depending on the model)
* Includes both input and output text
* Acts as the model's "working memory" for the entire conversation
* Processes information sequentially from beginning to end
* Often exhibits recency bias (paying more attention to later content)
* Varies significantly between models 

## Why Context Window Matters

* Information Access: Determines how much text the model can analyze at once, enabling document processing, code review, or handling lengthy conversations
* Reasoning Capacity: Larger windows allow for more complex multi-step reasoning by providing more space for detailed thinking
* Cost Efficiency: Understanding context windows helps optimize token usage and reduce API costs
* Performance Impact: Strategic context management improves response quality by ensuring relevant information remains accessible
* Application Design: The context window size influences how applications must be built to effectively work with LLMs
