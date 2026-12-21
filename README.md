# Prompt Duel

A small LLM playground that runs one prompt on two setups side by side.

- Pick a model, temperature and system prompt for each side
- Answers stream in together, with time to first token, total time and token count
- Vote for the better answer and keep score until you reload

## Run
Open `index.html` in a browser and paste a [Groq API key](https://console.groq.com/keys).
The key is kept in memory only. Never commit it.
