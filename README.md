# @nutzy/schema

Zod schemas and inferred TypeScript types for Nutzy jobs and companies.

```ts
import {
  jobSchema,
  companySchema,
  type JobFrontmatter,
  type CompanyFrontmatter,
} from "@nutzy/schema";
```

## Updating the schema

1. **Edit** [src/index.ts](src/index.ts) — add/change fields on `jobSchema`, `companySchema`, or their building blocks.
2. **Build locally** to type-check:
   ```bash
   npm run build
   ```
3. **Commit and push** your changes to `main`.
4. **Bump the version** following [semver](https://semver.org/):
   - `npm version patch` — bug fix or internal-only change
   - `npm version minor` — new optional field (backwards compatible)
   - `npm version major` — removed/renamed field, or stricter validation (breaking)
5. **Push the tag** — this triggers [.github/workflows/publish.yml](.github/workflows/publish.yml) which publishes to npm via Trusted Publishers (no token needed).
   ```bash
   git push --follow-tags
   ```

## WhatsApp flows (`whatsappFlows`): the WhatsApp conversations per job

`whatsappFlows` on a job turns on its WhatsApp card and the bot. The format is fixed: one key per WhatsApp message, in send order.
The JSON holds only **the text and the media**; the bot adds the timing, the
buttons, the carousel and the tracked apply link.

### `exclusiveInfo` (required): before applying. T0 = the candidate's first message.

| Key | Sent | JSON fields | Buttons (added by the bot) |
| --- | --- | --- | --- |
| `message1Welcome` | right away | `paragraphs`, with `{link}` | – |
| `message2OfficePhotos` | T0 + 2.5 h, carousel | `paragraphs`, `photos[]` (2 or 3 × `{ src, alt? }`) | "Solliciteer direct" on each card |
| `message3TipsAndPermission` | T0 + 20 h | `paragraphs`, with `{link}` (only the tips: the bot adds the question "may I message you again?") | "Ja, graag" / "Nee, bedankt" |
| `message4ReadyToApplyReminder` | T0 + 23 h, only after "Ja, graag" | `paragraphs`, with `{link}` | "Ik twijfel nog" / "Stop" |
| `message5GoodEnoughReminder` | T0 + 47 h, only after "Ja, graag" | `paragraphs`, with `{link}` | "Ik twijfel nog" / "Stop" |
| `message6ShowInterestReminder` | T0 + 71 h, only after "Ja, graag" | `paragraphs` (the bot adds a line to similar jobs) | "Solliciteer direct" (link) |

Every message but the first goes out at 08:00, 12:30 or 19:00. Applying through a WhatsApp link ends
these messages and starts `afterApply`.

### `afterApply` (optional): after applying. T0 = the moment they applied. Omit it = no WhatsApp card after applying.

| Key | Sent | JSON fields |
| --- | --- | --- |
| `message1ApplicationReceived` | right away | `paragraphs` |
| `message2Video` | T0 + 2.5 h, the video with the text as caption | `video` (ebnd.nl filename or URL, `.mp4`), `paragraphs` |
| `message3InterviewTips` | T0 + 20 h | `paragraphs` |

- `paragraphs`: one string per paragraph; the bot puts an empty line between them.
- Placeholders: `{naam}` (first name, may be empty), `{vacature}`, `{bedrijf}`,
  `{groet}` (Goedemorgen / Hoi / Goedenavond, by the time it is sent),
  `{link}` (the apply form, tagged per message). `{link}` is required in messages 1, 3, 4 and 5 of
  `exclusiveInfo` and not allowed anywhere else: 2 and 6 get an apply button.
  Any other `{…}` fails validation.
- Max length (all paragraphs together): 1024 characters for a message with
  buttons or media, 4096 for plain text. Placeholders count at the length they can get once filled
  in (`{link}` = 260). Message 3 keeps 100 free for the question and message 6 330 for the line to
  similar jobs.
- Video: at most 16 MB, H.264 "Main" or "Baseline" without B-frames, AAC. The schema only checks `.mp4`;
  `npm run upload-content-whatsapp` in Nutzy converts and uploads it.

```json
"whatsappFlows": {
  "exclusiveInfo": {
    "message1Welcome": { "paragraphs": ["Hoi {naam}! Hier is wat je nog niet wist over *{vacature}*.", "👉 {link}"] },
    "message2OfficePhotos": {
      "paragraphs": ["📸 Zo ziet het er binnen uit bij {bedrijf}."],
      "photos": [{ "src": "<cloudflare-image-uuid>" }, { "src": "<cloudflare-image-uuid>" }]
    },
    "message3TipsAndPermission": { "paragraphs": ["💡 *Tips*\n✅ …", "👉 {link}"] },
    "message4ReadyToApplyReminder": { "paragraphs": ["Klaar om te solliciteren? 🚀", "👉 {link}"] },
    "message5GoodEnoughReminder": { "paragraphs": ["Twijfel je of je genoeg kunt? …", "👉 {link}"] },
    "message6ShowInterestReminder": { "paragraphs": ["Laat weten dat je interesse hebt! …"] }
  },
  "afterApply": {
    "message1ApplicationReceived": { "paragraphs": ["Je sollicitatie is binnen ✅"] },
    "message2Video": { "video": "achter-de-schermen.mp4", "paragraphs": ["🎬 Zo ziet een week er écht uit"] },
    "message3InterviewTips": { "paragraphs": ["💡 *Tips voor je gesprek* …"] }
  }
}
```

## Local development

```bash
npm install
npm run build
```

Output lands in `dist/` (gitignored, npm-published).

## Consumers

`zod` is a peer dependency — installers bring their own:

```bash
npm i @nutzy/schema zod
```
