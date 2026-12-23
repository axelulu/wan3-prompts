# Wan 3 prompts

Sixteen copy-ready prompts for Alibaba's Wan 3.0 video model, written with the sound in the prompt: spoken lines, effects and ambience, multi-shot scenes for clips of 15 to 30 seconds, and image to video.

> Maintained by the team behind [Wan3](https://wan3.app/), an independent web app that runs Wan 3.0. We are not affiliated with, endorsed by or sponsored by Alibaba. Copy and adapt the prompts for any app or API that runs Wan 3.0.

Wan 3.0 is a video generation model from Alibaba. Alibaba announced its beta on August 7, 2026; Alibaba Cloud Model Studio's documentation describes clips of up to 30 seconds at up to 1080p with sound generated in the same pass (read on November 25, 2026).

## Contents

- [Anatomy of a Wan 3.0 prompt](#anatomy-of-a-wan-30-prompt)
- [The prompt library](#the-prompt-library)
- [Multi-shot prompts](#multi-shot-prompts)
- [Image to video](#image-to-video)
- [Where to run them](#where-to-run-them)
- [Use and license](#use-and-license)

## Anatomy of a Wan 3.0 prompt

Wan 3.0 generates sound with the picture, so a prompt that only describes visuals leaves the soundtrack to chance. Write the scene first, then the sound, then the shots.

- **Subject and action:** who is on screen and what they do
- **Setting and light:** place, weather, time of day
- **Camera:** one move, such as dolly-in, orbit, tracking or static
- **Sound:** the spoken line in quotes, then effects, ambience and music
- **Shots for long clips:** “Shot 1 (0–5 s)…, Shot 2 (5–10 s)…”

Change one thing at a time: swap the subject, the place or the sound and keep the structure, so you can see what changed.

## The prompt library

Use 5 or 10 seconds for a prompt with one shot and 15 or 30 seconds for a prompt with several shots. Prompts that start from “the uploaded” picture need a starting image.

### Dialogue and lip-sync

**Diner confession**

```text
Two friends at a diner counter at 2 a.m. The woman in a yellow raincoat says “I quit today.” The man laughs and says “Finally.” Close-up, warm neon light, cups clinking, rain outside.
```

**Weather report**

```text
A TV weather presenter in a blue suit points at a storm map and says “Bring an umbrella tomorrow.” Studio lighting, medium shot, a soft music bed.
```

**Rooftop call**

```text
A teenager on a rooftop at dusk holds a phone and says “I can see the whole city from here.” Wind, distant traffic, slow push-in.
```

**Product pitch**

```text
A smiling founder holds a matte black water bottle and says “It keeps ice for two days.” Clean studio, shallow depth of field, upbeat acoustic music.
```

### Sound-led scenes

**Street violinist**

```text
A street musician plays violin in light rain at night, neon reflections on wet stone. The music, footsteps and rain are audible. Slow dolly-in.
```

**Blacksmith**

```text
A blacksmith hammers a glowing blade, sparks flying, each strike ringing out, bellows breathing. Low angle, firelight.
```

**Forest morning**

```text
Sunlight through pine trees, birdsong, a stream over stones, a deer lifts its head. Static wide shot, soft mist.
```

**Night market**

```text
A crowded night market: sizzling grills, vendors calling out, scooter horns. Handheld tracking shot past food stalls, steam and lanterns.
```

### Multi-shot scenes (15–30 seconds)

**Morning routine**

```text
Shot 1 (0–5 s): an alarm rings in a small apartment and a hand switches it off. Shot 2 (5–10 s): she opens the curtains and city sounds come in. Shot 3 (10–15 s): she pours coffee at the window. Gentle handheld camera.
```

**Lighthouse storm**

```text
Shot 1 (0–5 s): wide shot of storm waves hitting the rocks below a lighthouse. Shot 2 (5–10 s): the camera pushes toward the lit window. Shot 3 (10–15 s): inside, a keeper writes in a logbook by lamplight. Thunder, wind, a scratching pen.
```

**Skate line**

```text
Shot 1 (0–5 s): a skateboarder glides through an empty plaza at sunset. Shot 2 (5–10 s): a kickflip over a bench, the landing clap. Shot 3 (10–15 s): she rolls away toward the camera. Wheels on concrete, tracking shot.
```

**Kitchen short film**

```text
Shot 1 (0–6 s): a grandmother kneads dough, flour in the air. Shot 2 (6–12 s): a child says “Can I help?” and she laughs. Shot 3 (12–18 s): both press cookie cutters. Shot 4 (18–24 s): the oven door opens to golden cookies. Soft piano, warm light.
```

### Image to video and vertical

**Portrait comes alive**

```text
Starting from the uploaded portrait: she blinks, turns her head toward the window and smiles, a breeze moves her hair, slow push-in, quiet room tone.
```

**Product turntable**

```text
Starting from the uploaded product photo: the camera orbits slowly around it, a soft rim light sweeps across, a subtle electronic hum.
```

**Matcha pour (9:16)**

```text
Vertical close-up of hands whisking matcha and pouring it over ice, soft morning light, the whisk and the ice audible.
```

**Dog catch (9:16)**

```text
Vertical slow-motion shot of a golden retriever leaping to catch a ball on a beach, waves and a happy bark.
```

## Multi-shot prompts

Alibaba's guide describes multi-shot storyboards for text to video, with 4 to 6 seconds per shot and timestamps. Number the shots, give each its time range, and keep the same description of each character in every shot so faces and clothes stay consistent. The storyboard format is described in [Model Studio's Wan3.0 guide](https://help.aliyun.com/en/model-studio/wan3-video-generation-guide).

## Image to video

With a starting image, describe what changes, not what is already in the picture: the motion, the camera and the sound. “She turns and smiles, the wind lifts her scarf, the camera pushes in, café chatter” works better than describing her again.

## Where to run them

- Through Alibaba Cloud Model Studio, Alibaba's own service: see its [Wan3.0 video page](https://www.alibabacloud.com/help/en/model-studio/wan3-0-video).
- On [Wan3](https://wan3.app/), in the browser. Its [prompt page](https://wan3.app/wan-3-prompts) has this library with a Try it button that opens a prompt in the generator; copying a prompt is free and generating a clip uses credits.

## Use and license

Use the prompts for anything, including commercial work; a video you make from them needs no credit. Run them within the rules of the app or API you use, and check Alibaba's terms for any rules that apply to Wan output.

The text of this collection is licensed under [CC BY 4.0](LICENSE). If you republish the collection itself, credit Wan3 with a link to https://wan3.app/.

[`prompts.json`](prompts.json) has the same prompts and groups for scripts.

Last updated: December 22, 2026.
