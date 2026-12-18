# Voice assistant: turn-taking

Notes on making a conversation with the Echo feel natural: not clipping the
first word, hearing a reply given the moment the answer ends, and being able to
interrupt. Measured on two Dots running v1.6-jr in December 2026.

## Where the audio goes

`biscuit-mic-hub.py` serves two feeds:

- **`assistant.sock`**: 8 adaptive beams (`pmos8`), `--clean-on-echo`, and
  deliberately `--no-aec`. LVA reads it through `biscuit-mic-direct.sh` in
  64 ms blocks (1024 samples, 16 kHz mono S16LE) and uses it both for the wake
  word and as the command audio sent to Home Assistant.
- **`call.sock`**: SpeexDSP echo cancellation against a software playback
  reference (240 ms tail), residual echo suppression, noise suppression and AGC
  to -20 dBFS.

In LVA's `process_audio()` every block is offered to `handle_audio()` **before**
it is tested for the wake word. `handle_audio()` drops it unless a run is
streaming.

## Problems and status

| Problem | Cause | Status |
| --- | --- | --- |
| First word after "Alexa" clipped | The detection block, and everything before it, arrived while not streaming and was dropped | `--wake-preroll-seconds` (0.2 s on Biscuit) replays the newest blocks right after the `VoiceAssistantRequest` |
| A reply given as the answer ends is lost | `--continue-conversation-delay` 0.5 s, with audio dropped during it | Planned: no delay, replay only audio after playback finished, then tune 50-150 ms of overlap |
| False wakes hold the mic for 15 s (15 of the kitchen's 21 runs in one day had no words) | Nothing ended a run with no speech before Home Assistant's own timeout | `--wake-no-speech-seconds` (3 s on Biscuit) ends a wake-word run that has had no `STT_VAD_START`; `--wake-clip-dir` (opt-in) saves the audio around each wake for threshold tuning |
| No barge-in: "Alexa" during an answer is ignored | `wakeup()` rejects a wake word while a run is active, and the assistant feed has no echo cancellation | Planned, see below |

### Pre-roll

Home Assistant's ESPHome satellite queues a run's audio in arrival order with no
timestamps, so sending buffered blocks after the request reads as if the stream
had opened earlier. Sender and replay are on the same audio thread, so nothing
interleaves. Too much pre-roll includes the end of "Alexa" itself, which
speech-to-text then transcribes; 200-300 ms back from the end of the detection
block is the useful range.

### False wakes

Over 136 logged runs, every recognised command had `STT_VAD_START` before its
transcript, and in the six with HA debug timing it came 1.07-1.79 s after the
run started. The runs a 3 s cutoff ends had `STT_VAD_END` with no start: silent
false wakes. The cutoff is enforced only after the process has seen Home
Assistant send `STT_VAD_START` once. Each wake logs `Speech N s after the wake
word`, so the margin can be checked on real use.

Wake clips save the 2 s before and at the detection, the audio the model fired
on, which Home Assistant never receives, plus up to 3 s after. They are named by
outcome (`speech`, `nospeech`, `nospeech-kept`, `ended`), so the model can be
rerun over them at other cutoffs. They are stereo: left is the command audio, right is
what the wake model scored after the wake-input gain. They record the room around every wake, so
they are off unless `VA_WAKE_CLIP_DIR` is set.

### Missed wakes

"Alexa" run straight into a command often doesn't wake the Dot at all. The wake
model averages its output over a sliding window and fires above the cutoff
(0.55 bedroom, 0.65 kitchen). `--wake-near-miss-score` logs the peak of every
rise that comes close without firing, and of every detection, and saves the
3 s before a near miss when wake clips are on. Whether missed run-on wakes peak
just under the cutoff (a threshold change) or far below it (a model change)
decides the fix.

### Barge-in

- Track explicit speaking state for TTS and announcements. On a wake word while
  speaking: clear any continuation, stop playback (mpv's stop runs the done
  callback synchronously), end the old run with `VoiceAssistantRequest(start=False)`
  if needed, ignore stale callbacks, then start a new run. Revisit the 2 s
  wake refractory. "Stop" stays cancel-only.
- **Use the call feed while the Echo is playing.** Measured in an empty kitchen
  during playback: the assistant feed rose 6-7 dB above its baseline, while the
  call feed fell *below* baseline, about 50 dB under the playback level, with no
  20 ms frame above -45 dBFS. Double-talk, whether a user's short reply such as
  "no" survives the residual suppression, is not yet tested and has to be before
  this ships.

## Upstream and alternatives

- Upstream [linux-voice-assistant](https://github.com/OHF-Voice/linux-voice-assistant)
  v2.0.0 has a stop word during TTS and listening during the wake sound; it keeps
  a 1.5 s buffer only for its `second_verification` pipeline. Related issues:
  #117, #313, #509.
- Home Assistant 2026.12's Labs "next-generation voice" adds server-side wake
  verification, though not for "Alexa"; Assist is still turn-based.
- A full-duplex route (Gemini Live or OpenAI realtime through a bridge such as
  pipecat, with Home Assistant over MCP) is possible later and needs the same
  good local echo cancellation as barge-in does.
