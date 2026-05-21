# Status Dump for Desktop Claude

Context handoff from web session → desktop session. Read this whole file before responding.

## Where things stand

- **RunPod**: continuing to run for the duration.
- **Purpose of the RunPod / diarization work**: mine source audio from existing episodes so we can train the app to recognize the host's voice.
- **This is a one-time setup.** Once it's done, we run the app and crank out episodes. Not an ongoing process.
- **Why we're doing it**: the app isn't accurate enough right now. The hope is that analyzing all these episodes will yield enough unique, host-specific audio (target: **5–10 minutes per host**) to train the app properly.
- **Pain point**: the diarization stack (pyannote / "Syde") has been installed and running for **4 days** just to get this source material. That's the entire reason for the delay.

## POC status

- **POC is 4 days late** because of the above.
- Last render I saw used **still images** — I approved those, and the render was mostly right.
- **Problem**: inside a ~22-second Hamilton clip, there were interjections from the caller and/or other hosts. The audio is **polluted**.
- If we lip-sync that clip as-is, it will be **wrong** — the mouth would be syncing to someone else's voice.
- The clip needs to be **cut up** the way we discussed, so only the host's actual speech remains for lip-sync.

## Open decision

- Web Claude gave me **4 options** for how to handle the cut-up / cleanup of those polluted clips.
- I haven't picked one yet. Need to decide which path forward.

## What I need from desktop Claude

1. Acknowledge you've read this.
2. Remind me what the 4 options were (or help me reconstruct them) so I can pick one.
3. Help me unblock the POC.
