# Wispr Guide

A comprehensive guide to using Wispr, an on-device audio and video transcription tool.

## What is Wispr?

**Wispr** is a macOS application that transcribes audio and video files using on-device AI models. It processes files locally on your machine without sending data to external servers, ensuring privacy. It's built for transcribing meetings, podcasts, interviews, voice memos, and video content.

**Home Page**: https://wispr.stormacq.com/

**GitHub**: https://github.com/sebsto/wispr

## Installation

### Prerequisites
- macOS (Intel or Apple Silicon)
- Disk space for models (typically 500 MB - 3 GB depending on model size)

### Install via Homebrew
```bash
brew tap sebsto/macos
brew install wispr
```

### Install from Source
```bash
git clone https://github.com/sebsto/wispr.git
cd wispr
swift build -c release
```

## Basic Usage

### Simple Transcription
```bash
wispr recording.m4a
```

Output is printed to stdout by default.

### Save to File
```bash
wispr podcast.mp3 --output transcript.txt
```

### Specify Model and Language
```bash
wispr meeting.mp4 --model large-v3 --language en
```

## Supported File Formats

- **Audio**: MP3, WAV, M4A, FLAC, AAC
- **Video**: MP4, MOV

## Available Models

List all downloaded models:
```bash
wispr --list-models
```

Currently available models:
- **parakeet-v3** — 483 MB (recommended for general use)

Models can be downloaded on-demand during first use.

## Command Options

```bash
wispr <file> [OPTIONS]

ARGUMENTS:
  <file>                  Path to the audio or video file to transcribe

OPTIONS:
  --model <model>         Model name for transcription (default: parakeet-v3)
  --language <language>   Language code (e.g., en, fr, ja, es, de, etc.)
  --output <output>       Save transcript to file (if not specified, prints to stdout)
  --verbose               Show progress and timing information
  --list-models           List all downloaded models
  --version               Show Wispr version
  -h, --help              Show help information
```

## Examples

### Transcribe an Audio File
```bash
wispr interview.mp3
```

### Save Transcript with Specific Model
```bash
wispr podcast.m4a --model parakeet-v3 --output podcast_transcript.txt
```

### Transcribe Video Meeting
```bash
wispr meeting_recording.mp4 --language en --output meeting_notes.txt
```

### Transcribe French Audio
```bash
wispr conference.wav --language fr --output conference_fr.txt
```

### Transcribe with Progress Information
```bash
wispr long_podcast.mp3 --verbose --output transcript.txt
```

### Transcribe Japanese Voice Memo
```bash
wispr voice_memo.m4a --language ja
```

### List Available Models
```bash
wispr --list-models
```

## Common Use Cases

### 1. Transcribe Podcast Episodes
```bash
wispr episode_1.mp3 --output episode_1_transcript.txt
# Process multiple episodes
for file in *.mp3; do
  wispr "$file" --output "${file%.mp3}_transcript.txt"
done
```

### 2. Meeting Transcription
```bash
wispr zoom_recording.mp4 --language en --output meeting_transcript.txt
```

### 3. Interview Recording
```bash
wispr interview.m4a --verbose --output interview_notes.txt
```

### 4. Batch Process Audio Files
```bash
#!/bin/bash
for audio_file in *.mp3 *.wav *.m4a; do
  [ -e "$audio_file" ] || continue
  echo "Transcribing: $audio_file"
  wispr "$audio_file" --output "${audio_file%.*}_transcript.txt" --verbose
done
```

### 5. Language-Specific Transcription
```bash
# English
wispr english_audio.mp3 --language en

# French
wispr french_audio.mp3 --language fr

# Japanese
wispr japanese_audio.m4a --language ja

# Spanish
wispr spanish_podcast.mp3 --language es

# German
wispr german_interview.wav --language de
```

## Language Codes

Wispr supports many languages. Common language codes:

| Language | Code |
|----------|------|
| English | en |
| French | fr |
| German | de |
| Spanish | es |
| Italian | it |
| Portuguese | pt |
| Dutch | nl |
| Swedish | sv |
| Japanese | ja |
| Chinese (Simplified) | zh |
| Chinese (Traditional) | zh-TW |
| Korean | ko |
| Russian | ru |

## Tips & Tricks

### 1. Extract Audio from Video First
If you have a large video file, extract just the audio to save processing time:
```bash
ffmpeg -i video.mp4 -q:a 9 -n audio.mp3
wispr audio.mp3 --output transcript.txt
```

### 2. Transcribe and Edit Simultaneously
Output directly to editor:
```bash
wispr recording.m4a | code -  # Open in VS Code
wispr recording.m4a | vim -   # Open in Vim
```

### 3. Monitor Progress
Use `--verbose` flag to see processing time:
```bash
wispr large_file.mp4 --verbose --output transcript.txt
```

### 4. Quiet Mode for Scripting
Redirect stderr to suppress verbose output:
```bash
wispr audio.mp3 --output transcript.txt 2>/dev/null
```

### 5. Pipe to Text Processing
```bash
# Convert to uppercase
wispr recording.m4a | tr '[:lower:]' '[:upper:]'

# Count words
wispr podcast.mp3 | wc -w

# Find specific topics
wispr meeting.mp4 | grep -i "deadline"
```

### 6. Create Transcript Metadata
```bash
echo "=== Transcript: $(basename recording.m4a) ===" > metadata.txt
echo "Date: $(date)" >> metadata.txt
echo "Duration: $(ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 recording.m4a)" >> metadata.txt
echo "" >> metadata.txt
wispr recording.m4a >> metadata.txt
```

## Troubleshooting

### Command Not Found
```bash
which wispr
# If not found, ensure Homebrew installation completed
brew install sebsto/tap/wispr
```

### Model Download Issues
Wispr downloads models automatically on first use. If downloads fail:
- Check internet connection
- Verify disk space available
- Try again (some downloads may be slow)

### Slow Transcription
- Processing speed depends on file length and CPU
- Longer files take proportionally longer
- Use `--verbose` to see timing information
- Close other applications to free up resources

### Output File Not Created
```bash
# Ensure directory exists
mkdir -p output_directory
wispr audio.mp3 --output output_directory/transcript.txt

# Check write permissions
ls -ld output_directory
```

### Language Detection Issues
If transcription quality is poor:
- Explicitly specify the language: `--language en`
- Ensure audio quality is reasonable
- Try a different model if available

## Supported Languages

Wispr supports transcription in 99+ languages including:
- Major languages: English, Spanish, French, German, Italian, Portuguese, Dutch
- Asian languages: Japanese, Chinese (Simplified/Traditional), Korean, Vietnamese, Thai
- Other languages: Russian, Arabic, Hebrew, Hindi, Polish, Turkish, etc.

For full language list, refer to the GitHub documentation.

## Performance Tips

1. **Model Size vs Speed**: Larger models are more accurate but slower
2. **Audio Quality**: Clear audio transcribes faster and more accurately
3. **Language Specification**: Specifying language improves speed and accuracy
4. **Batch Processing**: Process files overnight or during off-peak hours

## Use Cases

- **Podcast transcription** — Convert audio episodes to readable text
- **Meeting notes** — Transcribe zoom/teams recordings
- **Interview archives** — Create searchable transcripts
- **Voice memos** — Convert voice notes to text
- **Content creation** — Generate show notes and summaries
- **Accessibility** — Create captions for video content
- **Research** — Transcribe interviews and focus group recordings
- **Language learning** — Create transcripts for non-native speaker content

## Privacy

Wispr processes all audio and video **entirely on your local machine**. No files or audio data are sent to external servers. This makes it ideal for:
- Confidential business meetings
- Personal voice recordings
- Sensitive interviews
- Private medical or legal content

## Resources

- **Official Website**: https://wispr.stormacq.com/
- **GitHub Repository**: https://github.com/sebsto/wispr
- **Issue Tracker**: https://github.com/sebsto/wispr/issues
- **Releases**: https://github.com/sebsto/wispr/releases
