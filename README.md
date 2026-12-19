> _"Reject common sense to make the impossible possible!"_
>
> — Kamina, _Tengen Toppa Gurren Lagann_

## 💾 Journey started in the 1990s...

...when my father assembled a **🌈 ZX Spectrum with 48KB RAM**.
He didn't connect a cassette recorder 📼, so my brother and I were just playing _in_ **BASIC**.

No tape drive, no save button — just raw RAM and stubbornness.

### 🛠️ Still stubborn, now in Open Source

**Archeologist, diagnostician, and part-time architect in the JS/TS world.**  
If you spent years thinking you were the problem while configuring `tsconfig`, take a deep breath, it wasn't you.

All of it unfolds against the backdrop of one epic siege in `nodejs/nodejs.org`, [`#9394`](https://github.com/nodejs/nodejs.org/pull/9394) ([all PRs by `@alexicum`](https://github.com/nodejs/nodejs.org/pulls?q=author%3Aalexicum) ![check](https://img.shields.io/badge/PRs-check-6e7781?style=flat-square)), where **half-cached Turborepo orcs**, a **single monolithic `tsconfig` cyclops**, and a **wounded `eslint`** guard the gates. Splitting configs to TypeScript solution style, scoping ESLint, and tuning caching already shaved **`−39.1%`** off warm `tsc` builds.

While that front raged, I kept shifting reserves wherever common sense needed backup. First came the trenches of `microsoft/TypeScript`, digging up relics everyone had quietly learned to live with, bugs Ryan Cavanaugh, Andrew Branch, and the almighty AI finally helped put down. A **~5-year-old** quirk where alphabetical filenames outranked `index.ts` barrels in auto-imports fell first ([`#64034`](https://github.com/microsoft/TypeScript/issues/64034) → [`#64035`](https://github.com/microsoft/TypeScript/pull/64035) ![merged](https://img.shields.io/badge/PR-merged-8250df?style=flat-square)), followed by a **~5-year-old** folder-prefix false positive haunting re-export diagnostics ([`#64029`](https://github.com/microsoft/TypeScript/issues/64029) → [`#64107`](https://github.com/microsoft/TypeScript/pull/64107) ![closed](https://img.shields.io/badge/issue-closed-8250df?style=flat-square)).

Next came quick raids into `cloudflare/workers-sdk`: untangling the conditional `exports` matrix (`types` / `browser`) in [`#17029`](https://github.com/cloudflare/workers-sdk/issues/17029) ![done](https://img.shields.io/badge/issue-done-8250df?style=flat-square) got me drafted straight into the **`VOUCHED`** volunteer squad.

Along the way, field notes from the `#9394` siege went upstream into `vercel/turborepo`'s tactical maps ([`#15354`](https://github.com/vercel/turborepo/pull/15354) ![merged](https://img.shields.io/badge/PR-merged-8250df?style=flat-square)), adding intra-package solution-style TS config docs to `typescript.mdx`.

Then another strike hit `microsoft/TypeScript-Website`: **~6 years** of broken `tsconfig` hover docs (`esModuleInterop` and friends) quietly misleading developers right inside their editors, until [`#3735`](https://github.com/microsoft/TypeScript-Website/issues/3735) ![closed](https://img.shields.io/badge/issue-closed-8250df?style=flat-square) forced the legacy generator out through [`#3736`](https://github.com/microsoft/TypeScript-Website/pull/3736) and [`#6907`](https://github.com/SchemaStore/schemastore/pull/6907).

And ahead stands the fortress itself: `vitejs/vite-ts-monorepo-rfc` ([issues by `@alexicum`](https://github.com/vitejs/vite-ts-monorepo-rfc/issues?q=author%3Aalexicum), [`#6`](https://github.com/vitejs/vite-ts-monorepo-rfc/issues/6#issuecomment-6166236383) ![rfc](https://img.shields.io/badge/RFC-quiet-6e7781?style=flat-square)). Behind its walls sit monorepo TS solution-style references and `source` condition architecture. The battlements are silent for now, and our troops are closing in.

---

Still no cassette recorder — **Follow** before the RAM resets: here we break conventional wisdom, pull off occasional engineering miracles, and turn **ClosedSource** into **Unified & LinkedSource** by wiring isolated ecosystems together and keeping bold ideas `cross-alive`.

<p align="right">
  <img src="to-be-continued.webp" alt="To be continued" height="30" />
</p>
