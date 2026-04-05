# n8n Telegram Image Generator Bot 🤖🎨

This n8n workflow allows you to create a Telegram bot that generates high-quality images using AI. It uses **Google Gemini** for smart prompt engineering and **OpenAI (DALL-E)** for the final image generation.

## Features
- **Prompt Engineering**: Automatically enhances user text into detailed prompts using Gemini.
- **Image Generation**: Uses OpenAI's DALL-E to generate visually stunning images.
- **Memory**: Remembers conversation context for better interactions.
- **Easy Deployment**: Just import the JSON and set up your API keys.

## Prerequisites
- An [n8n](https://n8n.io/) instance (self-hosted, Cloud, or Desktop).
- A Telegram Bot Token from [@BotFather](https://t.me/botfather).
- A Google Gemini API Key from [Google AI Studio](https://aistudio.google.com/).
- An OpenAI API Key from the [OpenAI Platform](https://platform.openai.com/).

## Setup Instructions

### 1. Configure Environment Variables
1.  Copy the `.env.example` file to a new file named `.env`.
2.  Fill in your API keys in the `.env` file.
    > [!IMPORTANT]
    > Never share your `.env` file or commit it to a public repository!

### 2. Import the Workflow
1.  Open your n8n workspace.
2.  Click on the **Workflows** tab and create a **New Workflow**.
3.  Click the menu (three dots) in the top-right corner and select **Import from File**.
4.  Choose the `telegram-image-gen-workflow.json` file from this repository.

### 3. Set Up Credentials in n8n
For each of the following nodes, you'll need to create or select credentials:
- **Telegram Trigger/Send Photo**: Add a new "Telegram API" credential and paste your bot token.
- **Google Gemini Chat Model**: Add a new "Google Gemini(PaLM) API" credential and paste your API key.
- **Generate an Image (OpenAI)**: Add a new "OpenAI API" credential and paste your API key.

## How to Use
1.  Start your Telegram bot (send `/start`).
2.  Type any description of an image you'd like to generate (e.g., "A futuristic city in the clouds").
3.  The bot will enhance your prompt and send you the generated image!

## Workflow Structure
- **Telegram Trigger**: Listens for new messages.
- **AI Agent (Gemini)**: Acts as a prompt engineer to refine your request.
- **OpenAI Node**: Generates the image based on the refined prompt.
- **Telegram Send Photo**: Sends the final image back to you.

---
*Created with ❤️ using n8n*
