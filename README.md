This workflow makes a simple AI chatbot that:

Receives chat messages (via the chatTrigger node).

Passes the message to an AI Agent powered by Google Gemini.

Keeps the chat context (via a Memory node).

Automatically replies through the same chat channel.

Essentially, it’s a self-contained AI chat system inside n8n — no WhatsApp, no email — just direct chat messages through the built-in n8n chat or webhook interface
