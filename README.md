# Монтаж рілсів — інструменти

| Інструмент | Де лежить | Команда для перевірки |
|---|---|---|
| yt-dlp | системно (pip) | `yt-dlp --version` |
| FFmpeg | системно | `ffmpeg -version` |
| Node.js | системно | `node -v` |
| whisper.cpp + модель small | `tools/whisper.cpp` | див. нижче |
| Remotion | `remotion/` | `cd remotion && npx remotion studio` |

## Субтитри українською (Whisper)

```bash
# 1. Звук з відео у WAV 16 кГц
ffmpeg -i video.mp4 -ar 16000 -ac 1 audio.wav
# 2. Розпізнавання → файл субтитрів audio.wav.srt
tools/whisper.cpp/build/bin/whisper-cli -m tools/whisper.cpp/models/ggml-small.bin -l uk -osrt -f audio.wav
```

## Завантажити відео

```bash
yt-dlp -o "input/%(title)s.%(ext)s" "ПОСИЛАННЯ"
```

## Remotion

```bash
cd remotion
npx remotion studio          # редактор у браузері
npx remotion render MyComp out/video.mp4
```

`tools/whisper.cpp` і модель у git не зберігаються (≈500 МБ) — їх ставить скрипт встановлення середовища.
