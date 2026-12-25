# Hinglish Hook Generator

A small, dependency-free Python CLI that helps Hinglish creators write a
**Triple Hook** script for Instagram Reels and YouTube Shorts.

The first three seconds decide whether a viewer stays. This tool keeps those
seconds structured:

1. **Context** — say immediately what the video is about.
2. **Lean** — add curiosity, proof, a pain point, or a surprising detail.
3. **Snapback** — flip the expectation with a contrarian twist.

Then it adds an optional body line and one clear comment question.

## Why this exists

Many short-video scripts start slowly, repeat the same point, or end without
giving viewers anything to discuss. This project turns a simple hook method
into a repeatable checklist for creators who write in Hinglish.

It does **not** write the whole video for you. You bring the idea and the
twist; the tool helps you arrange the opening and ending cleanly.

## Requirements

- Python 3.10 or newer
- No third-party packages

## Install

Clone the repository and install it in editable mode:

```bash
git clone https://github.com/jk532235-prog/hinglish-hook-generator.git
cd hinglish-hook-generator
python -m pip install -e .
```

You can also run it without installing:

```bash
PYTHONPATH=src python -m hinglish_hook_generator --example
```

On Windows PowerShell:

```powershell
$env:PYTHONPATH = "src"
python -m hinglish_hook_generator --example
```

## Quick start

Print the built-in example:

```bash
hinglish-hook --example
```

Output:

```text
Triple Hook
1. Context:  Loki villain tha, sabko pata hai.
2. Lean:     Lekin usne woh sacrifice kiya jo bade heroes bhi nahi kar paye.
3. Snapback: Uska glorious purpose throne nahi tha, akele sabko bachana tha.

Script
Loki villain tha, sabko pata hai. Lekin usne woh sacrifice kiya jo bade heroes bhi nahi kar paye. Uska glorious purpose throne nahi tha, akele sabko bachana tha. No crown, no praise, sirf khamoshi aur halki si relief. Secret Wars mein woh aayega ya nahi? Comment mein batao.
```

## Direct mode

Use this when you already know your three hook lines:

```bash
hinglish-hook \
  --context "Thor Doom se haar gaya" \
  --lean "Odinforce ke baad bhi woh ruk gaya" \
  --snapback "Lekin Doom ne use maara hi nahi" \
  --body "Woh apne dost ki yaad se haar gaya" \
  --ending "Kya tum bhi ruk jaate? Comment mein batao"
```

## Story mode

Use this when you have a topic, a character, and a twist, but need a first
draft of the opening:

```bash
hinglish-hook \
  --topic "Secret Wars" \
  --character "Loki" \
  --twist "Villain hi sabse bada hero nikla" \
  --tone debate
```

Story mode is only a starting point. Rewrite the lines in your own voice
before recording.

## Tones

When you do not pass `--ending`, `--tone` chooses the comment question:

| Tone | Ending style |
| --- | --- |
| `emotional` | Asks viewers what they would have done |
| `exciting` | Asks for a theory about what happens next |
| `debate` | Asks viewers to pick a side |

## Output formats

Plain text is the default. Markdown adds a visual checklist, and JSON is
useful if another script will consume the result:

```bash
hinglish-hook --example --format markdown
hinglish-hook --example --format json
```

Save a Markdown script:

```bash
hinglish-hook --example --format markdown > my-script.md
```

## Python API

```python
from hinglish_hook_generator import build_triple_hook

hook = build_triple_hook(
    context="Loki villain tha, sabko pata hai",
    lean="Lekin usne woh sacrifice kiya jo bade heroes bhi nahi kar paye",
    snapback="Uska glorious purpose throne nahi tha",
    tone="debate",
)

print(hook.script)
print(hook.to_markdown())
```

## Creator checklist

Before recording, check:

- [ ] The first frame shows the context in large text
- [ ] Voice, visual, and on-screen text match in the first 3 seconds
- [ ] Every spoken line has a matching visual
- [ ] No visual repeats back-to-back
- [ ] The ending asks one clear comment question
- [ ] Facts and spoilers are labelled honestly

## Run the tests

```bash
python -m unittest discover -s tests -v
```

## Examples

See [`examples/`](examples/) for ready-to-edit direct-mode, story-mode, and
Markdown examples.

## Roadmap

- More Hinglish hook templates
- Hindi (Devanagari) output option
- Script timing estimate for 30-second and 45-second videos
- Export a line-by-line visual storyboard

## Contributing

Issues and pull requests are welcome. Please keep examples original, avoid
long copyrighted dialogue, and add a test when you change behaviour.

## License

MIT. See [`LICENSE`](LICENSE).
