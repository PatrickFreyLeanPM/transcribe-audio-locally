### Skill: Audio/Video to Transcription

Convert audio/video files to WAV format using ffmpeg, then transcribe with local Whisper model to Markdown or text.

#### When to use this skill:
- When user mentions audio/video transcription
- When files need processing to WAV format first
- For batch processing of audio files
- For internal documentation generation

#### How it works:
1. Detect input file format
2. Convert to WAV using ffmpeg
3. Process with local Whisper model
4. Output as Markdown/text with timestamps

#### Requirements:
- ffmpeg installed (v4.4 or newer)
- Python Whisper library (installed locally)
- Sufficient disk space for WAV conversion

#### Example workflow:
```markdown
[User] Please transcribe this .mp4 file.
[Skill] 1. Converting to WAV format
2. Transcribing with Whisper model
3. Generating Markdown with timestamps
```