# Immersive Voice Agent

Name a character, speak into your microphone, and hear it answer aloud in French: a local voice chat app for role-play.

![Gradio interface of Immersive Voice Agent running locally without API keys: character name, ambiance, voice mode, microphone, chat history, and a status box listing the three missing keys](docs/interface.png)

🇫🇷 Donnez un nom de personnage, parlez au micro : il vous répond à voix haute. Interface Gradio en français, en local.

## Try it

Needs [uv](https://docs.astral.sh/uv/). Same commands on Windows and Linux; run here on Windows with Python 3.12 (3.14 and later cannot install the pinned pydantic).

```bash
git clone https://github.com/Zlarien/universal-voice-agent.git
cd universal-voice-agent
uv venv --python 3.12
uv pip install -r requirements.txt
uv run python app.py
```

Output on Windows, shortened (run with `GRADIO_SERVER_PORT=8931`; the default port is 7860):

```text
Using CPython 3.12.16
Creating virtual environment at: .venv
Resolved 82 packages in 1.11s
Installed 82 packages in 9.85s
Running on local URL:  http://127.0.0.1:8931
```

Open the URL. Without keys the app starts and lists the missing ones. To talk to a character, create a `.env` file in the folder, then restart:

```env
OPENAI_API_KEY=your-key
DEEPGRAM_API_KEY=your-key
ELEVENLABS_API_KEY=your-key
```

Optional: `OPENAI_MODEL` (default `gpt-6-luna`), `ELEVENLABS_VOICE_ID` (one voice for every character), `GRADIO_SERVER_PORT`.

## How it works

```mermaid
flowchart LR
  N[Character name] --> P[OpenAI chat model writes the profile]
  M[Microphone] --> S[Deepgram nova-2, French]
  S --> L[OpenAI chat model]
  P --> L
  L --> T{Voice mode}
  T --> E[ElevenLabs]
  T --> F[Free: FakeYou, then gTTS]
  E --> A[Audio in the browser]
  F --> A
```

Read first:

- [`app.py`](app.py): Gradio interface and the speech to text, chat, speech pipeline.
- [`free_voice_generator.py`](free_voice_generator.py): fallback voices without ElevenLabs.
- [`universal_agent_v3.py`](universal_agent_v3.py): experimental terminal agent (Daily.co, Pipecat).

More in [docs/details.md](docs/details.md): voice cloning, terminal agent, example characters.

## Tests

There is no automated test suite. The only check is that the three files compile:

```bash
uv run python -m py_compile app.py free_voice_generator.py universal_agent_v3.py
```

It prints nothing and exits with code 0.

## Limits

- The `gpt-6-luna` default has not been run against the live OpenAI API, and the voice IDs have not been played with an ElevenLabs key.
- ElevenLabs does not offer Voice Library voices through the API to free tier accounts ([docs](https://elevenlabs.io/docs/overview/capabilities/voices)). If a voice is refused, set `ELEVENLABS_VOICE_ID` or use the free voice mode (the three keys are still required).
- Transcription and interface are French only.
- The terminal agent is untested with current libraries. Its Pipeline mode does not send microphone audio to Deepgram or play the reply back, and its Realtime mode still uses `whisper-1`, which OpenAI [shuts down on 2027-02-26](https://developers.openai.com/api/docs/deprecations).

## Context

Personal project, started in February 2026, to chain speech to text, a language model and speech synthesis in one app. It runs locally and has no hosted demo.

Clone a voice only with that person's consent, and keep the app on `127.0.0.1`: anyone who can reach it spends your API credits.

## License

[MIT](LICENSE)
