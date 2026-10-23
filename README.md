# ENERGIE Design System · Sistema di Design ENERGIE

**One authoritative design foundation for ENERGIE Studio, corporate websites, campaign landing pages, editorial/social assets and future products. / Un'unica base visiva autorevole per Studio, siti istituzionali, landing di campagna, contenuti editoriali/social e prodotti futuri.**

> **Status / Stato:** v0.1 — foundation implementation. Official 2024 brand-book facts are identified separately from new digital UI decisions. Brand-owner sign-off and visual/browser testing are required for release.
>
> **Source / Fonte:** *ENERGIE — Brand Guidelines (2024)* (PowerPoint provided by the company). Do not redistribute the PowerPoint or embedded licensed photography through this repository.

## Start here / Inizia da qui

| | Italiano | English |
|---|---|---|
| Brand / Marchio | [Fondamenti](docs/it/fondamenti-marchio.md) | [Brand foundations](docs/en/brand-foundations.md) |
| UI / Componenti | [Componenti](docs/it/componenti.md) | [Components](docs/en/components.md) |
| Esperienze / Experiences | [Studio, siti e campagne](docs/it/esperienze.md) | [Studio, sites and campaigns](docs/en/experiences.md) |
| Voce / Copy | [Contenuti e tono](docs/it/contenuti-e-tono.md) | [Content and voice](docs/en/content-and-voice.md) |
| Implementazione / Adoption | [Guida](docs/it/adozione.md) | [Guide](docs/en/adoption.md) |

**Canonical machine-readable foundations:** [tokens/brand.tokens.json](tokens/brand.tokens.json), [tokens/themes.json](tokens/themes.json), [styles/energie.css](styles/energie.css), [locales](locales/).

**Visual showcase / Anteprima visuale:** [previews/index.html](previews/index.html). Open locally in any browser; use the EN/IT switch and Studio/Site/Campaign tabs. This is a representative **concept**, not live customer data or a deployed website.

**Normative summary / Riepilogo vincolante:** [DESIGN.md](DESIGN.md).

## Official palette / Palette ufficiale

| Name | Hex | Status |
|---|---|---|
| Forest / Verde scuro | `#1C291E` | official primary / primario ufficiale |
| Gold / Giallo oro | `#E8C100` | official primary / primario ufficiale |
| Olive / Verde oliva | `#354137` | official secondary / secondario ufficiale |
| Mist / Bianco-grigio | `#E9EAE9` | official secondary / secondario ufficiale |
| Clay / Arancio-terra | `#934C28` | official secondary / secondario ufficiale |
| Black / Nero | `#000000` | official neutral / neutro ufficiale |

**Type / Caratteri:** DM Sans (headings + CTAs / titoli + inviti all'azione); Roboto Sans / Roboto (body / testi correnti). Load font files under their own permitted licenses; proprietary brand-book font files are not included.

**Logo:** [provided ENERGIE vector](assets/logos/energie-logo-gold.svg), copied unchanged from the company Campaign OS repository. Its fill is `#EEBF00`, which differs from the 2024 brand-book gold `#E8C100`. Preserve the logo exactly; obtain explicit brand-owner approval before making or replacing an official variant.

## Product scopes / Ambiti

- **Studio:** calm, high-density, reliable operational UI; inspired by Cohere's editorial restraint and Linear's interaction clarity. Branded forest navigation with gold actions; real API states and honest metrics.
- **Corporate website:** expressive, nature-oriented, premium storytelling with accessible navigation, content, contact forms and SEO.
- **Campaigns:** conversion-led, flexible composition. Recruitment, video funnel, corporate service and product pages must *not* share a forced layout. A brand-consistent default is offered without preventing approved per-campaign customization.
- **Cross-channel:** email, social, PDF/reports, slides and banners reuse palette, typography, iconography, image treatment and tone; medium-specific sizes differ.

## Non-negotiables / Regole irrinunciabili

1. The official 2024 PowerPoint takes priority over external inspirations. / La presentazione ufficiale prevale sulle reference esterne.
2. Never stretch, recolor, fragment or recreate the logo. / Non deformare, ricolorare o ricostruire il logo.
3. Studio app UI and public campaigns have **separate theme scopes**. / Studio e campagne pubbliche hanno temi separati.
4. Support **Italian and English** content, controls, errors, accessibility labels and SEO metadata. / Interfaccia e contenuti in IT/EN.
5. Prioritize accessible contrast and keyboard UX. Gold text on white fails common WCAG text contrast; gold buttons use forest text.
6. Do not inject tracking pixels before applicable user consent; keep contact data out of public analytics events.
7. No unverified claims, fake KPIs or assumed photography licenses. / Nessun dato simulato presentato come reale.

## Local checks / Verifica locale

```bash
node tests/validate.mjs
# open previews/index.html in a browser
```

No build tools or external runtime dependencies are required for the documentation, tokens or showcase. Real application integrations remain in their own repositories.

## Source and ownership / Fonti e proprietà

- Brand authority / Autorità del marchio: *ENERGIE Brand Guidelines (2024)*.
- Existing company vector / Logo aziendale esistente: `energie-pivo/energie-campaign-os/apps/studio/public/energie-logo.svg`.
- Inspiration only / Solo ispirazione: Cohere, Linear and Oura design analyses; no third-party logos, proprietary fonts, brand photography or design assets copied.
- Review: [source register](guides/source-register.md) · [quality gates](guides/quality-gates.md).

**This repo governs design standards. It does not automatically restyle or deploy applications. / Questo repository definisce gli standard, ma non pubblica né modifica automaticamente le applicazioni.**
