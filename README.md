# esp32s3-tts

A tiny English text-to-speech voice that fits on an ESP32-S3 microcontroller.

**4.5M parameters. 4.79 MB in int8. One female voice, 24 kHz mono.**
No cloud, no GPU at run time. The chip talks on its own.

This model was **distilled from [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M)**:
Kokoro generated all 11.75 hours of training speech (8,749 sentences, voice
`af_sarah`), and this much smaller student learned to speak from that audio.
Zero human recordings were used as training audio.

## Credits

- **Teacher: Kokoro-82M** by hexgrad (Apache-2.0). This voice exists because
  Kokoro taught it. If you want the full-quality original, use Kokoro.
- **Architecture and training code:** adapted from
  [tiny-voca](https://github.com/n4ze3m/tiny-voca) by Muhammed Nazeem
  (Apache-2.0). No tiny-voca weights or audio are used; the voice is new.
- **Training texts:** the tiny-voca dataset sentence list (CC BY 4.0);
  underlying texts from LibriTTS-R (CC BY 4.0), Common Voice (CC0),
  LLM-written sentences and templates.
- **Alignment (annotation only):** `facebook/wav2vec2-lv-60-espeak-cv-ft`
  (Apache-2.0), used to time phonemes in the training data. None of its
  weights are part of this model.

## Measured results (v1, 2026-11-28)

Scored with faster-whisper (base.en) transcribing the model's own renders,
the same four test scripts used to compare Woof, tiny-voca and Kokoro:

| Test | Result |
|---|---|
| Walk prose (107 words) | 0.00% WER |
| Long form (198 words) | 0.00% WER |
| Expressive | 1.37% WER |
| Numbers, money, dates, phones | **Fail in v1**: money amounts and UK phone grouping are unreliable |

Known v1 weaknesses are being worked on in v2 (numeric coverage plus a text
normalizer). Prose is the strength today. Full ledger: `VERSIONS.md`.

## Files

- `weights-int8.npz` — per-channel int8 pack of the inference weights,
  4,786,822 bytes, measured. This is the size class that runs on the chip.
- `weights-fp32.pt` — the fp32 inference checkpoint (18.2 MB).
- `samples/test1_walk_prose.mp3` — v1 reading the walk prose script.

## Status

Trained and scored on host. On-chip flashing (int8 container export, board
definition and speaker path for an ESP32-S3 16 MB flash / 8 MB PSRAM panel)
is the next step. The architecture is the same class already demonstrated
running on ESP32-S3 hardware at about 0.75x real time.

## License

Apache-2.0 for this project's code and weights, matching the teacher and the
architecture source. Dataset texts keep their own CC terms above.
