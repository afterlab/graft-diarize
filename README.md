# graft-diarize

Speaker diarization for [Graft](https://github.com/afterlab/graft), as a separate plugin, with
[pyannote.audio](https://github.com/pyannote/pyannote-audio) (MIT). It adds one node, **Speaker diarization (pyannote)**
(`DiarizeSpeakers`, category Audio / Speech): who speaks when, and the speaker of each segment of Graft's Whisper speech to
text node, for subtitles with speaker names or multi-speaker dubbing (one voice per speaker through a Map node).

It is a separate repository because the pipeline weights are gated on Hugging Face (you accept their terms and download
them yourself) and because pyannote.audio needs torchaudio, which has no build for the torch of Graft's shared environment.
Read [NOTICE](NOTICE).

## Install

```sh
graft plugin add --yes <path-or-git-source-of-this-repository>
graft env sync graftext.diarize
```

The plugin has its own Python environment (`environment.group = "pyannote"`, torch 2.11 and torchaudio 2.11), about
3 GB with CUDA. Audio and lists pass between it and the built-in packs like between any two nodes.

## Weights

Accept the terms of `pyannote/speaker-diarization-community-1` (CC-BY-4.0) or `pyannote/speaker-diarization-3.1` (MIT,
which also needs `pyannote/segmentation-3.0` and `pyannote/wespeaker-voxceleb-resnet34-LM`) on Hugging Face and download
the whole repository into a folder, for example `diarization/speaker-diarization-community-1/`. The node takes that
folder's `config.yaml`; the sub-folders (`segmentation/`, `embedding/`, `plda/`) are read from beside it. Loading is
offline (no Hugging Face access, no token), and pyannote's usage metrics are switched off. For 3.1, edit its config.yaml
so the segmentation and embedding entries point at the local folders of the two models.

## Node

| Input | Meaning |
|---|---|
| `audio` | the recording (any rate, mixed to mono 16 kHz) |
| `pipeline` | `config.yaml` of the pipeline folder |
| `speakers` | number of speakers when known (0 = estimate); `min_speakers` / `max_speakers` bound the estimate |
| `overlaps` | keep overlapping speech; off (default) gives one speaker per moment, the form transcripts need |
| `label_prefix` | speakers are named this plus 1, 2, ... in order of first appearance (default `Speaker `); empty keeps `SPEAKER_00` |
| `cues` | Whisper speech to text's `cues` to label, or `starts` + `ends` lists |
| `label_text` | put the speaker before each cue's text (`Speaker 1: ...`) |

Outputs: `turns` (JSON `[{start, end, speaker}]`), `turn_starts`, `turn_ends`, `turn_speakers` (lists for Map),
`speakers` (one per given segment: the speaker overlapping it longest, or the nearest turn within 1 s), `cues` (the given
cues with a `speaker` field, ready for Save subtitles) and `speaker_count`.

## Example

`examples/whisper-diarized-subtitles.graft`: Load audio clip, Whisper speech to text (segment timestamps), Speaker
diarization labels each cue, Save subtitles writes an SRT with the speaker before each line.
