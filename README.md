# Heartbreakers Persona Fit Test

A fan-made, Persona-inspired character creation aid for the Heartbreakers setting. It compares answers across ten provisional traits and suggests Arcana/persona fits. It is a creative pilot, not a validated psychological assessment or diagnosis.

## Try the live pilot

[Open the anonymous 60-question test](https://persona-fit-test.persona-fit-hub.workers.dev/)

The live pilot is hosted on Cloudflare Workers. This repository contains its static page source and Persona concept art. The page includes an optional answer-submission flow to the private Wix pilot collection. Answers are not sent unless the participant checks the submission consent box and presses Submit. Participants can download their response instead. The test does not ask for a name or email; hosting providers may process ordinary connection data.

The pilot is intended for adults (18+). Do not submit identifying information in answers or filenames.

## Files

- `index.html` — questionnaire, provisional Arcana scoring, and optional response submission.
- `heartbreakers-personas/` — Persona concept illustrations referenced by the page.
- `pilot-response-analyzer.html` — offline analyzer for downloaded JSON response files; it processes the selected files in the browser and does not upload them.

## Run locally

Open `index.html` in a modern browser. Keep the `heartbreakers-personas` folder beside it so illustrations load. The questionnaire and offline response analyzer can run as static files. The optional Wix submission action may be limited by browser cross-origin rules when opened from a local file or a different host; use the live pilot link for submissions.

## Pilot status

Arcana profiles and the close-fit cutoff are provisional. Collected responses are for improving wording, reviewing match distributions, and estimating tie rates in this convenience sample. They do not establish that Arcana categories are scientifically validated personality types.

## Attribution

This is an unofficial fan project and is not affiliated with or endorsed by Atlus or SEGA. Persona names and related marks belong to their respective rights holders. Original project text and concept illustrations are included for this pilot; no reuse license is granted here.

