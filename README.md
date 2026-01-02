# Simple Chatbot

A lightweight conversational AI chatbot powered by Facebook's BlenderBot model.

## Overview

This project implements a simple command-line chatbot that uses the BlenderBot-400M-distill model from Hugging Face to generate natural conversational responses. The chatbot maintains conversation history to provide context-aware replies.

## Features

- Interactive command-line interface
- Conversation history tracking
- Uses pre-trained BlenderBot model for high-quality responses
- Lightweight and easy to run

## Requirements

- Python 3.7+
- transformers library

## Installation

1. Clone or download this repository
2. Install the required dependencies:

```bash
pip install transformers torch
```

## Usage

Run the chatbot:

```bash
python chatbot.py
```

Then type your messages at the prompt and press Enter to get responses from the chatbot. The chatbot will remember previous messages in the conversation.

Example:
```
> Hey, what's your favorite food?
I really enjoy trying different cuisines, but I think pizza is hard to beat!
> Nice! Have you ever been to Italy?
Not in person, but I'd love to visit someday. What about you?
```

Type `Ctrl+C` to exit the chatbot.

## How It Works

The chatbot uses:
- **Model**: facebook/blenderbot-400M-distill - A distilled version of BlenderBot fine-tuned for open-domain conversations
- **Tokenizer**: AutoTokenizer from Hugging Face for encoding/decoding text
- **History**: Maintains conversation history to provide context for more coherent responses

## License

This project uses the BlenderBot model from Facebook (Meta). Please refer to the model's documentation for license details.
