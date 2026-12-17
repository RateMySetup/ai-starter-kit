# Third-party notices

All product, project and company names mentioned (for example Microsoft, Playwright, Firecrawl, Anthropic, Claude, OpenAI, Codex, Superpowers, Caveman, Impeccable, UI UX Pro Max, Unslop, EGM, Google, GitHub, Claude Code, Setup Recommender) are trademarks or names of their respective owners. They are used only to describe compatibility and content. No affiliation or endorsement is implied.

## Grilling and Grill Me

Author: Matt Pocock. License: MIT.

Upstream repository: https://github.com/mattpocock/skills

Upstream paths:
- skills/productivity/grilling/SKILL.md
- skills/productivity/grill-me/SKILL.md

License source: https://github.com/mattpocock/skills/blob/main/LICENSE

Copied on 2026-11-25 from the existing local skill installation, including its UI metadata. All four supplied files are byte-identical to that local installation. Upstream SKILL.md content was inspected on the same date and matches, except that grilling differs from upstream in blank lines only (whitespace, no content change). The exact installed upstream revision is unknown; the hashes below identify the bundled files. No upstream version number is asserted.

SHA-256:

- `caaf8b8de1684f96e26b28f3c29189db5c89cce4b73e1c93d86164f66ef88637` — `skills/grill-me/SKILL.md`
- `c061e39c3e0f9d865fb1b97556d485704af2a8a58f4b8221a8917a5c2074a32b` — `skills/grill-me/agents/openai.yaml`
- `a146842ed93ca43d833550fa9adf02e58cb63c83fea9d4b4522995b82242d4e2` — `skills/grilling/SKILL.md`
- `1411d7df7d99b7e621a1ff8283c8133cc2464be63d064e52d8ce169c6800ee9b` — `skills/grilling/agents/openai.yaml`

### MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Playwright CLI skill

Author: Copyright (c) Microsoft Corporation. License: Apache-2.0 (full text in [licenses/Apache-2.0.txt](licenses/Apache-2.0.txt)).

Upstream repository: https://github.com/microsoft/playwright-cli, path `skills/playwright-cli`, commit `dc5f4d5616ab5a28ded12fd7101a4d49bd59a820` (2026-11-24). Copied unchanged on 2026-11-25. The upstream skill directory and repository root contain no NOTICE file. The skill needs the CLI: `npm install -g @playwright/cli@latest`.

SHA-256:

- `1c4c34000f6102ee71fe91bf25351a221f7da37f48f2d556e1756f66e17d356f` — `skills/playwright-cli/SKILL.md`
- `bf19aa4671e0a50a0fefa9c790f39124e803060eefe395042b723c29fcb7faa2` — `skills/playwright-cli/references/element-attributes.md`
- `c5b0719fef2cfdff50bd744051b2f9afc119775db4b48e9b2882c1cf3886797c` — `skills/playwright-cli/references/playwright-tests.md`
- `24b118e74598be72e73e24fe223d295b9099c85b1860a7c8f6e5690c9038fa2a` — `skills/playwright-cli/references/pr-attachments.md`
- `54e801c9663fc2b6d68ceb058cb1c360724c2499f42acc7852a68e83e5b5f37c` — `skills/playwright-cli/references/request-mocking.md`
- `eac97e0b77e723f8b1d7b64f276f92efa72f74453f45a805352d27ea1853a495` — `skills/playwright-cli/references/running-code.md`
- `2f4d953136cbfb998136095c064c38f4223ea049d6e13610e17db078dde8971c` — `skills/playwright-cli/references/session-management.md`
- `71e90f774b5a7d61367f2336940f30be7c5693d43197b63d1154634b99ae5045` — `skills/playwright-cli/references/storage-state.md`
- `b9c5dda349a469b9abf9f10f3787135e6521f433f5743de399a164e14e76f7ce` — `skills/playwright-cli/references/test-generation.md`
- `4e397e16e6bd92d8696cb815c4ee6dc4ce0be1da9e760e261a9c30b44c7857c7` — `skills/playwright-cli/references/tracing.md`
- `1c800b897824cb54394c34265d8ebffdbb530adfc8d612c5d798b667a1799f48` — `skills/playwright-cli/references/video-recording.md`

## Convert documents to Markdown

Author: Sideguide Technologies Inc. (Firecrawl). License: MIT.

Upstream repository: https://github.com/firecrawl/anydoc, path `skills/convert-documents-to-markdown`, commit `6feb6c2aedd69b97fa8af112ffeb187dcf79986e` (2026-11-18). Copied on 2026-11-25.

**Modified:** Rule 5 in `SKILL.md` was changed so that hosted OCR (`--ocr hosted`, upload to Firecrawl) runs only after the user explicitly agrees for that file and is never offered for company, customer or personal data. A modification note was added below the title. Hash below is of the modified file.

SHA-256:

- `1774730df79ad1636185b8cb71802102f39c12bae9986589fcc1a0f61d05f57b` — `skills/convert-documents-to-markdown/SKILL.md`

### MIT License

MIT License

Copyright (c) 2026 Sideguide Technologies Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Skill Creator

Original plugin by Anthropic: https://github.com/anthropics/claude-plugins-official, path `plugins/skill-creator`.
License: Apache-2.0. Referenced by the marketplace and pinned to a fixed commit; source is fetched from upstream on installation.

## Impeccable

Original plugin by Paul Bakaus: https://github.com/pbakaus/impeccable, path `plugin`.
License: Apache-2.0. Referenced by the marketplace and pinned to a fixed commit; source is fetched from upstream on installation.

## UI UX Pro Max (includes `slides`)

Original plugin by nextlevelbuilder: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.
License: MIT. Referenced by the marketplace and pinned to a fixed commit; source is fetched from upstream on installation. The `slides` skill is part of this plugin.

## Superpowers

Original plugin by Jesse Vincent: https://github.com/obra/superpowers
License: MIT. Referenced by the marketplace and pinned to a fixed commit; source is fetched from upstream on installation.

## Caveman

Original plugin by Julius Brussee: https://github.com/JuliusBrussee/caveman
License: Apache-2.0. Referenced by the marketplace and pinned to a fixed commit; source is fetched from upstream on installation. Claude uses the repository root; Codex uses plugins/caveman, matching the installed original package layout.

## Emil Kowalski skills (animate, review-animations, pick-ui-library, prototype)

Author: Emil Kowalski. License: MIT (full text in [licenses/MIT-emilkowalski-skills.txt](licenses/MIT-emilkowalski-skills.txt)).

Upstream repository: https://github.com/emilkowalski/skills, paths `skills/<name>`, commit `8660acef2380863cd8a6f40febd208e4f396d0d2` (2026-12-13). Copied unchanged on 2026-12-17. `animate` and `review-animations` mention further skills of the same repository (for example `improve-animations`, `choreograph`) that are not bundled here.

SHA-256:

- `129cddcba35dedacd307ef2de7f2c71e6d23efd9c1756dde44168241207581f9` — `skills/animate/RECIPES.md`
- `939215f29270167564e16538112ab4c4a344427665afe4c8d30cbf5b1d7c5e79` — `skills/animate/SKILL.md`
- `1b883627bc5b1fc7ed0b37dd5277ca37195b678e0474429af91129a179235d2f` — `skills/review-animations/SKILL.md`
- `2d2c28e9fe98dd55a879bafa1684827c812eb31f6b63fe578141d3978ddc664e` — `skills/review-animations/STANDARDS.md`
- `6a563113a951c2b06a2c67065070abab88e5ddc75ee1b44b75dec525c31308fc` — `skills/pick-ui-library/SKILL.md`
- `6c1d7a8d1f34dbc83a2e2068cd49f42107f1d02fb4e80369bb4e978d1e026b8d` — `skills/prototype/PICKER.md`
- `2b70c6a84f7dea0edee9be47987684437ebc7aa7d999c0b889b146318bd549b4` — `skills/prototype/SKILL.md`

## Agent Skills by Addy Osmani (security-and-hardening, ci-cd-and-automation)

Author: Addy Osmani. License: MIT (full text in [licenses/MIT-addyosmani-agent-skills.txt](licenses/MIT-addyosmani-agent-skills.txt)).

Upstream repository: https://github.com/addyosmani/agent-skills, paths `skills/<name>`, commit `57d90c8b288b6d87787e6451f24af6e095ef4488` (2026-12-02). Copied unchanged on 2026-12-17.

SHA-256:

- `61eb8050566ffab5ab0f891c247cacae615f685b83f0d9e02283561761ea692b` — `skills/security-and-hardening/SKILL.md`
- `873ee9a5a7471c09e828923975acb5f2acde3ccabbe53f6d68380e3f8c7508a5` — `skills/security-and-hardening/references/hardening-patterns.md`
- `594615c28ae13b90c53bf723aa5d43fd96dc2f0e707b3f56727dc91243a2815a` — `skills/security-and-hardening/references/shared/security-checklist.md`
- `db0d56d0c442442cc63bf7bc746ec71229535537e1c836309dfe5ece7c273b36` — `skills/ci-cd-and-automation/SKILL.md`

## pstack (sharpen, reframe, in-your-own-words)

Author: Lauren Tan. License: MIT (full text in [licenses/MIT-pstack.txt](licenses/MIT-pstack.txt)).

Upstream repository: https://github.com/backnotprop/pstack, paths `skills/<name>`, commit `6bece8d512647b86e9767a82d5ce79814c8fcd32` (2026-12-16). Copied unchanged on 2026-12-17. Only these three skills are bundled.

SHA-256:

- `aac4f8e6a1ffd70e3763314db37d3c2eb0cfea08bc63e98907aca6dae0343031` — `skills/sharpen/SKILL.md`
- `b9b07e5ea44b7e271957aedf60277653809da9e54bd90c0833fabcb384c7dc95` — `skills/sharpen/agents/openai.yaml`
- `1e2e8a11da838c9169dae6fb71257041cf4e91d58862d1629354648b9bd458f3` — `skills/reframe/SKILL.md`
- `b9b07e5ea44b7e271957aedf60277653809da9e54bd90c0833fabcb384c7dc95` — `skills/reframe/agents/openai.yaml`
- `fa8ba74e27d7be371dc270ec78bbf816411477d0dfab185356c861ac8dd413ad` — `skills/in-your-own-words/SKILL.md`
- `b9b07e5ea44b7e271957aedf60277653809da9e54bd90c0833fabcb384c7dc95` — `skills/in-your-own-words/agents/openai.yaml`

## ICM Architect

Author: Jake Van Clief. License: MIT (LICENSE file inside `skills/icm-architect/`).

Upstream repository: https://github.com/RinDig/icm-architect, repository root, commit `8bc2f5610d3843b3ffa31a142effe6b6337fef3c` (2026-10-23). Copied on 2026-12-17 without `.git` and `README.md`; all other files unchanged.

SHA-256:

- `e13cd56a64956720629206c84499871594585bb3e17b6ef01ccca570cf38ce1d` — `skills/icm-architect/LICENSE`
- `f655cd999ab3181ed04e00ad5eaa2733b69481765d5231b6cfe79a9b6222e96a` — `skills/icm-architect/SKILL.md`
- `796986da1d3d8033728b3473f85f7338561d14de1d54ebce80f937ad41cbc0c5` — `skills/icm-architect/assets/templates/CONTEXT.md`
- `47dc45325ae63f7169452390e57570d51bf1eb877d46f4e610fa36a7e86a1590` — `skills/icm-architect/assets/templates/bundle-schema.md`
- `5d106bd372da8e21daf838620aedb94db589d4fdbf9ca64f45ad13264e327e27` — `skills/icm-architect/assets/templates/claim.md`
- `eaac757f2b49329ecb9c8b4b32497510e1c4cb4ff1137dd3157c9e9410d02d01` — `skills/icm-architect/assets/templates/concept.md`
- `fb24127842997ef26df255725fedca524e7126b2106d0652342a6cdf2a154a6b` — `skills/icm-architect/assets/templates/context-map-node.md`
- `dcb86b14c2c4c0c33248028b18f49bde0442bb14e5b952a504f93939778f417f` — `skills/icm-architect/assets/templates/context-map-schema.md`
- `4ec16bd656ee04c726bf354cc053ec7c7fd8b913bc44843bfdfc04255e0abe0f` — `skills/icm-architect/assets/templates/entry.md`
- `54ef9c8d7cf863a4273faa2e735b8650281c281b1fe2573164caf29a285328f6` — `skills/icm-architect/assets/templates/keep-out.txt`
- `614bf1620533c2b0f48fde415caf3d0158b6b4847b80aa7e992b46a1bb1b1a3a` — `skills/icm-architect/assets/templates/object.md`
- `ab792e8c0ef28b31b5ed161bc61b3493b3d65a62322b0b21bc44a92b853208b9` — `skills/icm-architect/assets/templates/plan.md`
- `f29f4b4460f1634cf58324dd48e0c510eda34031026c8eb7da009219ee2a9707` — `skills/icm-architect/assets/templates/process.md`
- `69d31e7e17035948fa2c7b52e2d6096c770390c6bea06e9ff04b2ffe9b29b021` — `skills/icm-architect/assets/templates/questionnaire.md`
- `1711a98459b984771eb8302e31958ae87722d2c3e4620632676770c04a2f8f3c` — `skills/icm-architect/assets/templates/source.md`
- `29d1bd63ff41782dae4054d30a343f09156de1164d5063008f605e541b4e2e19` — `skills/icm-architect/assets/templates/stage-CONTEXT.md`
- `332b6be8d0f6d3a70e692ab6c6fa9e198acc61c35f6b05fce430b9cbfc5ebf53` — `skills/icm-architect/references/bundle-from-sources.md`
- `ac179d2fad14ded9bc727a28d4cfc1e215535870e8002cddf05c07d619c6001b` — `skills/icm-architect/references/core.md`
- `2fa1b9f3409902ef3b5b81b103bb50d0e44eb06209c971e443d741e9a7df291d` — `skills/icm-architect/references/forms.md`
- `233a45b4714f4c3f1f6a68c6100e7e6a5d3308837887f82625de03f9495df21a` — `skills/icm-architect/references/system-map.md`
- `7455d768c55b62251c10e0c89a18681d4672b9dc95c12e5613cb7114f0f4676d` — `skills/icm-architect/scripts/index.py`
- `c2bf754759e241300525d47bf01a584b22d4acd7f4e05a6867af6b89e9cf9d6b` — `skills/icm-architect/scripts/links.py`
- `c0c4c6f988604158869d9c0ccd1cf6fc1d78af49f11dbca1d927dbf95443d959` — `skills/icm-architect/scripts/quotes.py`
- `87468fa256780e32be7384d2e4a1d36761f313487fb11f3b5557f22bbbfaea24` — `skills/icm-architect/scripts/viz.py`

## Unslop

Original plugin by Damir Sokolovsky: https://github.com/heydamir/unslop
License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Referenced by the marketplace and pinned to a fixed commit; source is fetched from upstream on installation. Not copied into this repository; no changes made by this kit.

## EGM (Elephant-Goldfish-Model)

Original plugin by Google LLC: https://github.com/google/elephant-goldfish-model
License: Apache-2.0. Referenced by the marketplace and pinned to a fixed commit; source is fetched from upstream on installation. No source code of it is stored in this repository, so no NOTICE file is redistributed.

## Claude Code Setup

Original plugin by Anthropic: https://github.com/anthropics/claude-plugins-official, path `plugins/claude-code-setup`. Listed in this marketplace as `setup-recommender`, because plugin names starting with `claude-` are reserved for Anthropic. The listing name is chosen by this kit, not by Anthropic.
License: Apache-2.0. Referenced by the marketplace and pinned to a fixed commit; source is fetched from upstream on installation. No source code of it is stored in this repository, so no NOTICE file is redistributed.
