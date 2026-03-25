# /transcribe — Claude Code Audio Transcription Skill

A Claude Code slash command that transcribes any audio file with optional speaker diarization (who said what). Detects format, converts if needed, and generates professional transcripts.

## Features

- **Auto-detection** — Identifies audio format, codec, duration, and file size via `ffprobe`
- **Auto-conversion** — Converts unsupported formats and compresses large files via `ffmpeg`
- **Smart chunking** — Splits files > 25 MB into segments, transcribes each, and concatenates
- **3 API backends** — Groq (fastest), OpenAI Whisper, or AssemblyAI
- **Speaker diarization** — Identifies individual speakers with `--speakers` flag (via AssemblyAI)
- **Language auto-detection** — Or force a language with `--lang fr|en|es|...`
- **Post-transcription options** — Save to file, summarize, translate, or generate meeting notes

## Installation

### 1. Copy the skill

```bash
# Clone the repo
git clone https://github.com/ljniox/claude-skill-transcribe.git

# Symlink into your Claude Code commands
ln -s "$(pwd)/claude-skill-transcribe/transcribe.md" ~/.claude/commands/transcribe.md
```

Or simply copy `transcribe.md` to `~/.claude/commands/`.

### 2. Prerequisites

**ffmpeg** and **ffprobe** must be installed:

```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt install ffmpeg
```

### 3. API Keys

Set at least one API key in your environment or in `~/.claude/settings.json`:

| API | Env Variable | Use Case | Free Tier |
|-----|-------------|----------|-----------|
| **Groq** | `GROQ_API_KEY` | Fast transcription (recommended) | Yes |
| **OpenAI** | `OPENAI_API_KEY` | Transcription (alternative) | No |
| **AssemblyAI** | `ASSEMBLYAI_API_KEY` | Speaker diarization | 100h/month |

**Via Claude Code settings:**

```json
// ~/.claude/settings.json
{
  "env": {
    "GROQ_API_KEY": "your_key_here",
    "ASSEMBLYAI_API_KEY": "your_key_here"
  }
}
```

**Or via shell:**

```bash
export GROQ_API_KEY=your_key_here
export ASSEMBLYAI_API_KEY=your_key_here
```

## Usage

### Basic transcription

```
/transcribe path/to/audio.mp3
```

### With speaker identification

```
/transcribe path/to/meeting.m4a --speakers
```

### Force language

```
/transcribe audio.wav --lang fr
```

### Full options

```
/transcribe path/to/file.m4a --speakers --lang en
```

## How it works

```
Audio file → ffprobe (detect) → ffmpeg (convert if needed)
                                        ↓
                              ┌─────────┴──────────┐
                              │                     │
                        No diarization        --speakers
                              │                     │
                    Groq / OpenAI API      AssemblyAI API
                      (Whisper)          (speaker_labels)
                              │                     │
                              └─────────┬──────────┘
                                        ↓
                              Formatted transcript
                                        ↓
                         Save / Summarize / Translate
                         / Meeting Notes (with speakers)
```

## API Priority

| Diarization? | Priority |
|---|---|
| **No** | Groq → OpenAI → AssemblyAI |
| **Yes** (`--speakers`) | AssemblyAI (required) |

## Supported Formats

All common audio formats are supported. Files are auto-converted to MP3 if needed:

`mp3` `m4a` `wav` `ogg` `flac` `webm` `mp4` `mpeg` `aac` `wma` `aiff` and more

## Post-Transcription Options

After transcription, the skill offers:

- **Save** — Export as `.txt` file
- **Summary** — AI-generated summary of the content
- **Translate** — Translate to another language
- **Meeting Notes** (with `--speakers`) — Structured notes with:
  - Participants and speaking time
  - Key topics discussed
  - Decisions made
  - Action items attributed to speakers

## License

MIT

## Author

[@ljniox](https://github.com/ljniox)
