# Details

## Voice modes in the web app

- **ElevenLabs** (default), model `eleven_multilingual_v2`.
- **Free**: replaces speech synthesis only. It tries FakeYou (community voices), then, only with `ALLOW_VOICE_CLONE=1`, an XTTS clone from a YouTube excerpt through a public Hugging Face Space, then gTTS. The XTTS Space returned an error when checked on 2026-12-23.

## Voice cloning

In the web app, tick **Clonage de voix** and upload `.mp3` or `.wav` samples: the files are sent to ElevenLabs. The terminal agent clones the files found in `voice_samples/<name>/`. Neither path is blocked by `ALLOW_VOICE_CLONE`, which only covers the YouTube excerpt.

Clone a voice only with the person's consent. Do not use it to impersonate a real person or deceive anyone.

## Terminal agent (experimental)

It needs its own virtual environment, because its dependencies conflict with Gradio 4.44.1. These commands were not run in the 2026-12-25 check.

```bash
uv venv venv-terminal --python 3.12
uv pip install --python venv-terminal "pipecat-ai[daily,openai]" python-dotenv deepgram-sdk==3.10.1 elevenlabs==1.58.1 aiohttp loguru rich
```

Activate `venv-terminal`, then run `python universal_agent_v3.py`.

`.env` needs `OPENAI_API_KEY` and `DAILY_ROOM_URL` (plus `DAILY_TOKEN` for a private room). Pipeline mode also needs the Deepgram and ElevenLabs keys.

- **Realtime** mode: OpenAI Realtime, speech to speech.
- **Pipeline** mode: incomplete (see Limits in the README).

## Characters to try

| Character | Style | Suggested ambiance |
| --- | --- | --- |
| Yoda | inverted syntax | Foret |
| Gandalf | kind, mysterious | Taverne |
| Darth Vader | deep, threatening | Vaisseau Spatial |
| A submarine captain | precise, commanding | Sous-marin |

## Hugging Face Spaces

No public Space exists. To make one, choose the Gradio SDK, add this header at the top of the Space's README, and put the three keys in **Settings > Variables and secrets** (never upload `.env`).

```yaml
---
title: Immersive Voice Agent
sdk: gradio
sdk_version: "4.44.1"
app_file: app.py
license: mit
---
```
