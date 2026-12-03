# Why diarized transcripts go wrong at timestamps, speakers, then punctuation

Three layers usually fail in order when a Python pipeline saves a diarized
transcript, and each layer fails in a way that looks like the next one. The
guide below is the checklist I use before blaming the ASR model, in the order
the output is produced.

## Layer 1: timestamps

Speaker diarization returns segments with start and end times. ASR returns
utterances, often split differently. If the pipeline joins them by segment
index, a single dropped utterance shifts every later row. Check with:

```python
merged = assign_speakers(asr_segments, diar_segments)
overlaps = [s for s in merged if s["start"] >= s["end"]]
assert not overlaps, overlaps[:3]
assert merged[0]["start"] <= merged[-1]["end"], "rows are not ordered"
```

Sorting by start time is not enough: diarization segments can overlap when two
people talk at once. Decide once whether the transcript keeps overlaps or
duplicates the sentence for both speakers, and say so in the schema. With
several thousand documents a silent shift is hard to spot, so run the check on
a random sample for every batch.

## Layer 2: speaker labels

`SPEAKER_00` is not stable across files. It is assigned per recording by
clustering embeddings, so the first speaker in `call_01.wav` and the first in
`call_02.wav` can be different people. Keep the labels as the model produced
them and do not re-derive them from ordering. If the product needs names, store
a mapping per recording, not per speaker. Moving labels between documents is the
single most common source of "all the wrong person" complaints.

## Layer 3: punctuation and text density

Modern ASR models emit punctuation but with limits, and long dyadic calls are
where the limits show. On 40-minute Korean and English calls I ran through
several hosted models in 2026, the failures line up:

- A run-on quote after a pause in turn-taking.
- Sentence breaks inserted at a speaker change rather than at the grammar.
- Comma splices where a filler word ("uh", "어") was cut from the middle.

These are post-processing problems more often than model problems. A model
trained on such dense two-speaker text without proper segmentation often returns
a near-agreeable text with punctuation drift, and every such output should be
checked against speaking-rate and pause statistics before it is trusted as
training data or a summary source. If you are training a punctuation model for
this kind of content, dataset labeling and the per-layer checks in this note
should be run on every release, not only when accuracy drops.

## Order of checks

1. Timestamp overlap and ordering: catches merge bugs before they reach
   reviewers.
2. Label stability: diff per-document label maps between runs.
3. Punctuation pass: count sentence lengths and speaker-change breaks against
   the sample you hand-checked.

Each layer can be fixed independently once you know which one broke. Most of my
long debugging days ended when I moved the first failing check one step earlier.
