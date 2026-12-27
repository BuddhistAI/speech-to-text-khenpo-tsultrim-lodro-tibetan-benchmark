---
pretty_name: Speech to text, Khenpo Tsultrim Lodrö (Tibetan)
license: mit
language:
- bo
tags:
- buddhism
- benchmark
- speech
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: test
    path: data/v1/test.jsonl
---

# Speech to text, Khenpo Tsultrim Lodrö (Tibetan) benchmark

**Version:** 0.1.0 · **Maturity:** Example · **Task:** speech-to-text · **Scorer:** `scorer/score.py` 0.2.0

This benchmark measures how well a model writes down the Tibetan speech of one teacher, Khenpo Tsultrim Lodrö.
It is **not ready to use**: 150 candidate clips are cut, but nobody has listened to them and nothing is transcribed.

## Data

- `review/sources.jsonl`: 20 candidate videos (28.5 hours), 0 with human-made Tibetan subtitles.
- `review/clips.jsonl`: 150 candidate clips of 16 to 24 seconds (52 minutes) from 18 videos.
- `data/v1/test.jsonl`: one item per checked clip. Empty for now.
- `audio/`: the clips, 16 kHz mono FLAC. `python3 scripts/get_audio.py` can rebuild a missing clip from YouTube.

## Coverage target

About 150 kept clips of 16 to 24 seconds (50 minutes), from at least 12 videos.
Include formal teachings and questions and answers, older and newer recordings, and good and poor audio.

## How the clips are picked

By script, from the first 20 minutes of each video: cut at pauses, skipping the first minute, and kept only where Whisper detects Tibetan and the voice matches the one heard in the most videos of this set.
The script can be wrong. Check that every kept clip really is Khenpo Tsultrim Lodrö, speaking Tibetan.

## Sources

Found by searching YouTube on 23 December 2026 and filtering titles and channel names by script.
Nobody has watched them yet, so some may contain another speaker, chanting, a translation or another language.
The videos belong to their publishers and do not state an open license. See [License and credit](#license-and-credit) before you reuse the audio.

| Video | Channel | Title | Minutes | Subtitles |
|---|---|---|---|---|
| [9sCSS-4AMNk](https://www.youtube.com/watch?v=9sCSS-4AMNk) | རོང་ཟོམ་བརྙན་འཕྲིན།RONGSOM CHANNEL榮松佛教頻道 | ༧སྐྱབས་རྗེ་རྫོང་སར་མཁྱེན་བརྩེ་དང་མཁན་ཆེན་ཚུལ་ཁྲིམས་བློ་གྲོས་ཟུང་ཐའེ་ཝན་དུ་གདན་འཛོམས་བགྲོ་ག | 94 |  |
| [W_OE1SlBAE4](https://www.youtube.com/watch?v=W_OE1SlBAE4) | Nyima Gyaltsen | མཁན་པོ་ཚུལ་ཁྲིམས་བློ་གྲོས། ༡ ནང་བསྟན་དང་ཚན་རིག་གི་རིགས་པའི་འཛིན་མཚམས། Khenpo Tsultrim Lodr | 82 |  |
| [gWkZ83Bbvwo](https://www.youtube.com/watch?v=gWkZ83Bbvwo) | Gyal Tsen | མཁས་དབང་ཚུལ་ཁྲིམས་བློ་གྲོས།21 | 5 |  |
| [zzTMzv9Y6jQ](https://www.youtube.com/watch?v=zzTMzv9Y6jQ) | Khenpo Tsulnam Renpoche | མཁན་ཆེན་༧ཚུལ་ཁྲིམས་བློ་གྲོས་མཆོག་གིས་ཨ་རིར་ཕྱི་རྒྱལ་ལ་ཡོད་པའི་བོད་རིགས་རྣམས་དམ་པའི་ཆོས་ཀྱི | 120 |  |
| [g7uwi2dsD4w](https://www.youtube.com/watch?v=g7uwi2dsD4w) | Nyima Gyaltsen | བོད་མི་གཞན་སའི་གྲོང་གྲོང་ཁྱེར་དུ་ཇི་ལྟར་གནས་དགོས།  མཁན་པོ། ཚུལ་ཁྲིམས་བློ་གྲོས། ཁ་བརྡ། ༢ ༽ | 36 |  |
| [o72jc_bxJOw](https://www.youtube.com/watch?v=o72jc_bxJOw) | Nyima Gyaltsen | མཁན་པོ་ཚུལ་ཁྲིམས་བློ་གྲོས། ༤ ནང་བསྟན་དང་ཚན་རིག་གི་རིགས་པའི་འཛིན་མཚམས། Khenpo Tsultrim Lodr | 129 |  |
| [qLtoXM8OVaU](https://www.youtube.com/watch?v=qLtoXM8OVaU) | 慧灯小组温哥华HuiDeng Vancouver Study Group | 20160327 མཁན་ཆེན་ཚུལ་ཁྲིམས་བློ་གྲོས་མཆོག་གིས་བོད་སྐད་ཐོག་ནས་ཨོ་སི་ཁྲི་ལིར་ཡབཀའ་སློབ་བརྩལ། | 128 |  |
| [QmCZ73F0fHc](https://www.youtube.com/watch?v=QmCZ73F0fHc) | Jonang Lineage | ༣.༨.བུད་མེད་དུས་ཆེན་ལ་ཆེད་གནང་བཀའ་སློབ། མཁན་ཆེན་ཚུལ་ཁྲིམས་བློ་གྲོས། ༢༠༢༡ | 40 |  |
| [5Dwj-1ZBa8k](https://www.youtube.com/watch?v=5Dwj-1ZBa8k) | Chogyaltsang  |  མཁན་པོ་ཚུལ་ཁྲིམས་བློ་གྲོས་གསུང། ༢༧  ཉང་གཏེར་བླ་མ་དམར་ཁྲིད་ཀྱི་ཞལ་གདམས་ཞུས་ལན་སྐོར། 2024 | 125 |  |
| [QPvNFpIsjbU](https://www.youtube.com/watch?v=QPvNFpIsjbU) | Chogyaltsang  | མཁན་པོ་ཚུལ་ཁྲིམས་བློ་གྲོས་གསུང། ༣༠  ཉང་གཏེར་བླ་མ་དམར་ཁྲིད་ཀྱི་ཞལ་གདམས་ཞུས་ལན་སྐོར། 2024 | 123 |  |
| [J7i3e3N498U](https://www.youtube.com/watch?v=J7i3e3N498U) | Chogyaltsang  | མཁན་པོ་ཚུལ་ཁྲིམས་བློ་གྲོས་གསུང། ༤༠  ཉང་གཏེར་བླ་མ་དམར་ཁྲིད་ཀྱི་ཞལ་གདམས་ཞུས་ལན་སྐོར། 2024 | 107 |  |
| [O_yXUgf9stM](https://www.youtube.com/watch?v=O_yXUgf9stM) | Tibet འབྲོག་མོ། | ༄། མཁན་ཆེན་ཚུལ་ཁྲིམས་བློ་གྲོས་མཆོག་གི་བཀའ་སློབ་གསར་པ་རྣ་བའི་བདུདརྩི། 🙏🙏🙏🌹🌹🌹￼ | 40 |  |
| [q8CN-ZEeD2c](https://www.youtube.com/watch?v=q8CN-ZEeD2c) | PATH OF SUPREME  TEACHING ཡང་དག་པའི་ལམ་སྟོན། | མཁན་ཆེན་ཚུལ་ཁྲིམས་བློ་གྲོས། སྐྱབས་འགྲོའི་ཚོམས། ལེ་ཚན་དང་པོ། 2022 | 62 |  |
| [5wT9pjtW0Gk](https://www.youtube.com/watch?v=5wT9pjtW0Gk) | Chogyaltsang  | མཁན་པོ་་ཚུལ་ཁྲིམས་བློ་གྲོས་གསུང། ༠༡  ཉང་གཏེར་བླ་མ་དམར་ཁྲིད་ཀྱི་ཞལ་གདམས་ཞུས་ལན་སྐོར། 2024 | 99 |  |
| [Vt5BGeXPdP8](https://www.youtube.com/watch?v=Vt5BGeXPdP8) | བྱམས་བརྩེ། | གསུང་གསར།   མཁན་པོ་ཚུལ་ཁྲིམས་བློ་གྲོས་མཆོག | 22 |  |
| [esyS0H2RrrU](https://www.youtube.com/watch?v=esyS0H2RrrU) | Chogyaltsang  | མཁན་པོ་ཚུལ་ཁྲིམས་བློ་གྲོས་གསུང། ༢༥  ཉང་གཏེར་བླ་མ་དམར་ཁྲིད་ཀྱི་ཞལ་གདམས་ཞུས་ལན་སྐོར། 2024 | 115 |  |
| [mW6oDPBo8TI](https://www.youtube.com/watch?v=mW6oDPBo8TI) | Chogyaltsang  | མཁན་པོ་ཚུལ་ཁྲིམས་བློ་གྲོས་གསུང། ༡༣  ཉང་གཏེར་བླ་མ་དམར་ཁྲིད་ཀྱི་ཞལ་གདམས་ཞུས་ལན་སྐོར། 2024 | 98 |  |
| [Pm8Gn-D43S8](https://www.youtube.com/watch?v=Pm8Gn-D43S8) | Talks at Google | The Scientist & the Monk / Khenpo Tsultrim Lodro + More / Talks at Google | 50 |  |
| [Tm0HlNl9_zk](https://www.youtube.com/watch?v=Tm0HlNl9_zk) | Thrangu Monastery Canada | Teaching on Zen and Vajrayana by Khenpo Tsultrim Lodro Rinpoche ( 15/05/2015) | 102 |  |
| [dtWRkP1pluc](https://www.youtube.com/watch?v=dtWRkP1pluc) | Naropa University | Khenpo Tsultrim Lodro Lecture at Naropa University | 121 |  |

## Transcribe and check

1. Download this repo with its `audio/` folder.
2. In `review/transcripts.tsv`, listen to each clip. Put `y` in `keep` if only the teacher speaks Tibetan in it. Fill in `setting`, `topic`, `audio_quality` and `transcript`.
3. Write what is said. Keep repeated words. Do not correct the grammar. A `draft`, taken from the video's subtitles where it has any, is only a starting point.
4. Run `python3 scripts/build_test.py`, then `python3 scripts/check.py`.

## Compare systems

```bash
python3 scorer/score.py --data data/v1/test.jsonl --predictions predictions.jsonl > scores.json
python3 scorer/compare.py systems/*.jsonl
```

`predictions.jsonl` has one line per item: `{"id": ..., "output": ...}`. Lower error rates are better. The main score is `ser`.

## License and credit

MIT for the code and lists in this repo. **The MIT license does not cover the audio.** The clips in `audio/` are short excerpts from public videos, shared here to test speech-to-text systems. The rights stay with their owners. If you own the rights to a clip and want it removed, open an issue in this repo. Transcribers and reviewers: none yet.
