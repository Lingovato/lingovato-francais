# Lingovato-Francais

**Apprends · Pratique · Parle | تعلّم · تدرّب · تحدّث**

A standalone Arabic-interface French conversation practice website. Six learning tracks inspired by CEFR A1–C2: 600 guided conversation prompts, 600 French vocabulary exercises (with Arabic meanings), and 36 bilingual four-turn dialogues. The practice prompts reuse pedagogical templates with distinct vocabulary targets; the content has not been independently CEFR-certified or proofread by an external French educator.

## الملفات | Files

- `index.html`: self-contained application, including the embedded exercise bank and dialogues.
- `exercise-bank.json`: editable source data for the 1,200 exercises.
- `dialogues.json`: editable source data for 36 dialogues.
- `README.md`: documentation and image credits.
- `.nojekyll`: disables Jekyll processing on GitHub Pages.

The HTML contains embedded copies of the JSON data. Editing a JSON file alone will not update the site; synchronize its corresponding embedded `BANK` or `LESSONS` constant in `index.html` as well.

## نشر الموقع على GitHub Pages

1. Create a public repository named `lingovato-francais` at https://github.com/new.
2. Extract the ZIP. Upload its contents directly to the repository root (not the ZIP itself). Commit changes.
3. Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Check the deployment in Actions. Open the HTTPS URL displayed in Pages.
5. If the GitHub username is Lingovato, the expected URL is https://lingovato.github.io/lingovato-francais/ .

## Microphone and pronunciation studio

Use Chrome on an HTTPS site, or `localhost` for local development (`python -m http.server 8000`). Browser compatibility and network access vary. Allow microphone access in site settings. Speech synthesis and recognition are configured for `fr-FR`. The availability of a French voice depends on the device/browser.

The pronunciation studio accepts up to 200 words / 2,000 characters. Listen to the reference, start recognition, read the text aloud and stop to compare. The report aligns recognized words against the reference using word-level edit distance; green means a matched word, red a different word, amber an omitted word and purple an added word. This is **not phoneme-, liaison-, stress- or accent-level assessment**. Speech recognition may use the browser provider's external servers. No proprietary server or API key is needed. Progress is stored locally and can be exported. The guided role-play and conversation prompts use self-assessment rather than AI conversation grading. No central accounts or official qualifications are provided.

## Photo credits

Real photographs, externally hosted; display depends on access to their source hosts. Images may be cropped for presentation using CSS. People in the photos are illustrative, not identified as students or endorsers.

- Café conversation: [Julio Lopez / Unsplash](https://unsplash.com/photos/two-young-women-talking-at-a-cafe-table-d7jgsEdPcpw), [Unsplash License](https://unsplash.com/license).
- Eiffel Tower from Bir-Hakeim bridge: [Chabe01 / Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tour_Eiffel_vue_depuis_pont_Bir_Hakeim_Paris_1.jpg), [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- Vieux Lyon: [Jeanne Menjoulet / Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Lyon_old_town_(34539654051).jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/).

## Validation and limitations

600 distinct French vocabulary targets and 600 distinct exact-text conversation prompts were checked programmatically. Each level contains 100 of each. JavaScript syntax and browser DOM rendering, vocabulary option generation, scoring and a simulated recognition session were tested. Actual deployment, live external photo loading and a real microphone session were not tested in the restricted development environment. No license is assigned to the original application/content here; third-party photos retain their own licenses. Publishing to a public GitHub repository exposes the source and exercise data.
