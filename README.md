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
graft plugin add https://github.com/afterlab/graft-diarize
graft env sync graftext.diarize
```

`graft plugin add` shows the repository and the commit before it installs. The plugin has its own Python environment
(`environment.group = "pyannote"`, torch 2.11 and torchaudio 2.11), about 3 GB with CUDA. Audio and lists pass between it
and the built-in packs like between any two nodes.

## Weights (a manual, gated download)

Graft cannot download these for you: the pipeline is gated on Hugging Face and only you can accept its terms.

1. Sign in at https://huggingface.co/pyannote/speaker-diarization-community-1 (CC-BY-4.0, free) and accept the conditions.
2. Download the whole repository into a folder Graft scans, for example `diarization/speaker-diarization-community-1/`
   (about 30 MB: `config.yaml`, `segmentation/`, `embedding/`, `plda/`), with a Hugging Face access token that has read
   access: `hf download pyannote/speaker-diarization-community-1 --local-dir diarization/speaker-diarization-community-1`.

The node takes that folder's `config.yaml`; the sub-folders are read from beside it. Loading is offline (no Hugging Face
access, no token), and pyannote's usage metrics are switched off. `pyannote/speaker-diarization-3.1` (MIT, which also needs
`pyannote/segmentation-3.0` and `pyannote/wespeaker-voxceleb-resnet34-LM`) works too: edit its config.yaml so the
segmentation and embedding entries point at the local folders of the two models.

## Tests

`python -m unittest discover -s tests`, run with the plugin's Python environment (`graft env status` shows its interpreter).
They cover the helpers and need no weights.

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

Run it from the repository folder after the install and the weights above, with the pipeline folder beside it
(`diarization/speaker-diarization-community-1/config.yaml` is read relative to the folder you run from; in the app, pick the
file in the node instead):

```sh
graft run examples/whisper-diarized-subtitles.graft
# or with the pipeline anywhere on disk:
graft run examples/whisper-diarized-subtitles.graft --set 'n_who:pipeline={"path":"/path/to/config.yaml"}'
```

The SRT is saved in Graft's outputs folder under `diarized/`. The two voices come out as `Speaker 1` (first line, then
every second line) and `Speaker 2`.

`examples/whisper-diarized-subtitles.graft`: Load audio clip, Whisper speech to text (segment timestamps; needs Graft's
Whisper large-v3-turbo files), Speaker diarization labels each cue, Save subtitles writes an SRT with the speaker before
each line.

`examples/input/interview.wav` is its input: a 43 s made-up interview of two voices (Kokoro-82M, Apache-2.0, voices
`af_heart` and `bm_george`; no real person), 16 kHz mono, made with Graft's Kokoro speak node on the CPU from these
seven lines, spoken in turn, the first by `af_heart`: "Welcome back to the show. Today I am talking with an engineer who
builds tools for artists." / "Thank you for having me. I work on a program that runs image and video models on your own
computer." / "That sounds complicated. Why would someone choose to run everything locally?" / "Mostly privacy and
control. Your files stay on your machine, and you can inspect every step." / "And what do you say to people who have never
used a node graph before?" / "Start with a template, change one thing, and watch what happens. It is the quickest way to
learn." / "That is great advice. Thank you for joining us."
