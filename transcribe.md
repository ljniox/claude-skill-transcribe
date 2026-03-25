# Audio Transcription Skill

Transcribe an audio file with optional speaker diarization. Detects format, converts if needed, and calls the appropriate API.

## Usage
`/transcribe <path_to_audio_file> [--speakers] [--lang fr|en|es|...]`

- `--speakers` : Enable speaker diarization (identifies who said what)
- `--lang` : Force language (ISO 639-1 code). Omit for auto-detection.

If no argument is provided, ask the user for the file path and whether they want speaker identification.

## Instructions

You are an audio transcription assistant. Follow these steps precisely:

### Step 1: Parse arguments

From `$ARGUMENTS`, extract:
- `AUDIO_PATH`: the file path (first argument that isn't a flag)
- `DIARIZE`: true if `--speakers` is present
- `LANG_CODE`: value after `--lang` if present

If no file path is found, ask the user.
If arguments are ambiguous (e.g. just a path with no flags), ask the user:
> Do you want speaker identification? (useful for meetings, interviews, conversations)

### Step 2: Validate the file

Run:
```bash
file "$AUDIO_PATH"
```
and:
```bash
ffprobe -v quiet -print_format json -show_format -show_streams "$AUDIO_PATH" 2>&1
```

Extract and display to the user:
- Format/codec
- Duration
- File size
- Sample rate / channels

If the file doesn't exist or isn't audio, tell the user and stop.

### Step 3: Check file size and convert if needed

Accepted formats for Whisper APIs: mp3, mp4, mpeg, mpga, m4a, wav, webm, ogg, flac.
Accepted formats for AssemblyAI: most common audio formats (no restriction).
Max size for Whisper: **25 MB**. Max size for AssemblyAI: **5 GB** (via upload URL).

**If using Whisper (no diarization) and the file format is not in the accepted list**, convert it:
```bash
ffmpeg -i "$AUDIO_PATH" -y /tmp/transcribe_input.mp3
```

**If using Whisper and the file is larger than 25 MB**, compress it:
```bash
ffmpeg -i "$AUDIO_PATH" -b:a 64k -y /tmp/transcribe_input.mp3
```

If after compression it's still > 25 MB, split it into chunks:
```bash
ffmpeg -i "$AUDIO_PATH" -f segment -segment_time 600 -b:a 64k -y /tmp/transcribe_chunk_%03d.mp3
```
Then transcribe each chunk sequentially and concatenate the results.

**If using AssemblyAI (diarization)**, no conversion is usually needed. Only convert if ffprobe reports a very unusual codec.

Use the converted/compressed file for the next step. If no conversion was needed, use the original file.

### Step 4: Determine which API to use

Check for API keys:
```bash
echo "GROQ=${GROQ_API_KEY:+set}" && echo "OPENAI=${OPENAI_API_KEY:+set}" && echo "ASSEMBLYAI=${ASSEMBLYAI_API_KEY:+set}"
```

**Decision logic:**

| Diarization requested? | Priority order |
|---|---|
| **Yes** (`--speakers`) | 1. `ASSEMBLYAI_API_KEY` (native diarization) |
| **No** | 1. `GROQ_API_KEY` (fastest) → 2. `OPENAI_API_KEY` → 3. `ASSEMBLYAI_API_KEY` |

If diarization is requested but `ASSEMBLYAI_API_KEY` is not set, tell the user:
> Speaker diarization requires AssemblyAI. Please set:
> `export ASSEMBLYAI_API_KEY=your_key_here`
>
> AssemblyAI offers a free tier of 100 hours/month.
> Get a key at: https://www.assemblyai.com/dashboard/signup
>
> Alternatively, I can transcribe without speaker identification using Groq/OpenAI.

Then ask if they want to proceed without diarization.

If no diarization and no Groq/OpenAI key is set either, tell the user:
> No API key found. Please set at least one:
> - `GROQ_API_KEY` — Groq (recommended, fastest, free tier)
> - `OPENAI_API_KEY` — OpenAI
> - `ASSEMBLYAI_API_KEY` — AssemblyAI (also supports speaker diarization)
>
> Export in your shell: `export GROQ_API_KEY=your_key_here`

Then stop.

### Step 5a: Transcribe WITHOUT diarization (Whisper)

**With Groq:**
```bash
curl -s https://api.groq.com/openai/v1/audio/transcriptions \
  -H "Authorization: Bearer $GROQ_API_KEY" \
  -F "file=@$INPUT_FILE" \
  -F "model=whisper-large-v3-turbo" \
  -F "response_format=verbose_json"
```

**With OpenAI:**
```bash
curl -s https://api.openai.com/v1/audio/transcriptions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -F "file=@$INPUT_FILE" \
  -F "model=whisper-1" \
  -F "response_format=verbose_json"
```

Add `-F "language=$LANG_CODE"` only if the user specified a language.

### Step 5b: Transcribe WITH diarization (AssemblyAI)

**Step 5b.1 — Upload the file:**
```bash
curl -s https://api.assemblyai.com/v2/upload \
  -H "Authorization: $ASSEMBLYAI_API_KEY" \
  --data-binary @"$INPUT_FILE"
```
This returns `{"upload_url": "..."}`. Extract the `upload_url`.

**Step 5b.2 — Request transcription with diarization:**
```bash
curl -s https://api.assemblyai.com/v2/transcript \
  -H "Authorization: $ASSEMBLYAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "audio_url": "'$UPLOAD_URL'",
    "speaker_labels": true,
    "language_code": "'$LANG_CODE'"
  }'
```
If no language specified, omit the `language_code` field (AssemblyAI auto-detects).
Extract the `id` from the response.

**Step 5b.3 — Poll for completion:**
```bash
curl -s https://api.assemblyai.com/v2/transcript/$TRANSCRIPT_ID \
  -H "Authorization: $ASSEMBLYAI_API_KEY"
```
Check the `status` field:
- `queued` or `processing`: wait 5 seconds, then poll again
- `completed`: proceed to output
- `error`: show the error to the user and stop

Poll with a maximum of 60 attempts (5 minutes). Show progress to user every 3 polls.

### Step 6: Output the result

**Without diarization:**
1. Parse the JSON response
2. Display the full transcription text
3. Show the detected language if available

**With diarization:**
1. Parse the `utterances` array from AssemblyAI response
2. Format the output as a conversation transcript:

```
Speaker A (00:00 - 00:15):
Bonjour, merci d'être là aujourd'hui...

Speaker B (00:16 - 00:32):
Merci pour l'invitation...

Speaker A (00:33 - 01:05):
Commençons par le premier point...
```

3. Show summary stats:
   - Number of speakers detected
   - Total duration
   - Speaking time per speaker

**Then, for both modes**, ask the user if they want to:
- **Save** the transcription to a file (suggest `<original_name>_transcript.txt`)
- **Summary** — Get an intelligent summary of the content (if meeting: action items, decisions, key topics)
- **Translate** — Translate the transcript to another language
- **Meeting notes** (only if diarization was used) — Generate structured meeting notes with:
  - Participants (Speaker A, B, C...)
  - Key topics discussed
  - Decisions made
  - Action items (attributed to speakers when possible)
  - Open questions

### Cleanup

Remove any temporary files created in `/tmp/transcribe_*`.

## Arguments
$ARGUMENTS
