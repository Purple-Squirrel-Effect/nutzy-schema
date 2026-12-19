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

## Wat de vacature niet zegt (`notInVacancy`) — the WhatsApp flow per job

`notInVacancy` on a job turns on the WhatsApp "Wat de vacature niet zegt" flow and the unlisted
`/extra` page. Its keys follow the WhatsApp messages in send order (T0 = the
candidate's first message). Only `message1Welcome.firstFact` is required.

| Key | Sent | Fields | Also on `/extra` |
| --- | --- | --- | --- |
| `message1Welcome` | right away | `firstFact` (required), `customText`, `customTextAfterApplying` | hero |
| `message2OfficePhotos` | T0 + 2.5 h, skipped without photos | `photos[]` (`{ src, alt? }`, max 10 sent), `customCaption` | gallery |
| `message3TipsAndPermission` | T0 + 20 h | `applicationTips[]`, `customText`, `customPermissionQuestion`, `customTextAfterApplying` | tips |
| `message4ReadyToApplyReminder` | T0 + 23 h, only after "Ja, graag" | `customText` | – |
| `message5NoCvNeededReminder` | T0 + 47 h, only after "Ja, graag" | `customText` | – |
| `message6GoodEnoughReminder` | T0 + 71 h, only after "Ja, graag" | `customText` | – |
| `message7LastChanceReminder` | T0 + 95 h, only after "Ja, graag" | `customText` | – |
| `extraPageVideo` | never in WhatsApp | `src`, `subtitle` | video |

- `custom*` fields replace Nutzy's default copy for that message; leave them out
  to use the default. Body text only: the bot adds the apply link, buttons and
  tracking itself. Max 700 characters.
- Placeholders: `{naam}` (first name, may be empty), `{vacature}`, `{bedrijf}`,
  `{groet}` (Goedemorgen / Hoi / Goedenavond, by the time it is sent).
  Any other `{…}` fails validation.
- After applying, the flow stops after message 3.

```json
"notInVacancy": {
  "message1Welcome": { "firstFact": "Op vrijdag lunchen we altijd samen." },
  "message2OfficePhotos": { "photos": [{ "src": "<cloudflare-image-uuid>", "alt": "Kantoor" }] },
  "message3TipsAndPermission": { "applicationTips": ["Vertel welk merk jij volgt"] },
  "message5NoCvNeededReminder": { "customText": "Laat cv lekker liggen. Bij {bedrijf} solliciteer je met naam + email binnen 1 minuut" },
  "extraPageVideo": { "src": "achter-de-schermen.mp4", "subtitle": "Achter de schermen" }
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
