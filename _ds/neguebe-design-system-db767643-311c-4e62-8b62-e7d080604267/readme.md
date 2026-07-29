# Neguebe Design System

Design system for **Neguebe Corretora de Seguros Ltda.**, a Brazilian insurance brokerage focused on corporate insurance, risk consulting, and personal/family lines. Contact: carlos.oliveira@neguebe.com.br · WhatsApp 11 97479-6311.

## Sources
- `uploads/WhatsApp Image 2025-12-11 at 11.28.49.jpeg` — official logo lockup (shield mark + wordmark + tagline "Cuidar do hoje, proteger o amanhã").
- `uploads/neguebe-logo.pdf` (renamed from "Apresentação do logotipo Neguebe.pdf") — 11-page brand presentation: logo rationale, official color palette (HEX/CMYK/RGB), typography (Poppins).
- A strategic brand-direction brief (pasted, not a file) covering positioning, tone, and a component/page wishlist — used to shape copy, IA, and the UI kits below, but the **PDF's colors/type are ground truth** wherever the brief's suggestions differed slightly.
- No codebase or Figma file was provided — no existing site/app UI to recreate. This system is built from brand fundamentals up.

## Brand concept
**Proteção inteligente** (intelligent protection). Neguebe is positioned as a risk-management consultancy that also transacts insurance — not a traditional "policy shop." The shield mark combines three ideas: the shield (protection), the rising line (financial growth/efficiency), and the mountain silhouette (resilience, perspective, solid footing in complex risk scenarios) — see the PDF's own rationale on page 2.

## Positioning in one line
"Protegemos o que importa. Simplificamos decisões complexas." Two audiences with distinct voice: **Empresas** (risk, continuity, patrimony, capital) and **Pessoas & Família** (life, health, future).

## Index
- `styles.css` + `tokens/` — colors, typography, spacing, radius/shadow custom properties.
- `assets/` — logo lockup, isolated shield mark, source files.
- `guidelines/` — foundation specimen cards (Colors, Type, Spacing, Brand) shown in the Design System tab.
- `components/` — 15 reusable UI primitives, grouped by concern (see below).
- `ui_kits/marketing-site/` — institutional site: hero, solutions, quote flow, testimonials, FAQ.
- `ui_kits/risk-dashboard/` — client-facing "Risk Intelligence Platform" dashboard.
- `SKILL.md` — portable skill definition for use in Claude Code.

## Components (15)
- **core/**: Button, Icon
- **forms/**: Input, Select, Checkbox, Radio
- **feedback/**: Badge, Alert, Tooltip
- **navigation/**: Tabs, ProgressSteps
- **data/**: Card, StatCard, Table
- **disclosure/**: Accordion

### Intentional additions
No source codebase defined a component inventory, so this is a from-scratch standard set sized to an insurance-consultancy site + client dashboard (quote flow, policy tables, KPI cards) rather than a generic library — no Toast/Modal/Switch were added since no flow in the brief calls for them yet.

## Content fundamentals
- **Language**: Brazilian Portuguese throughout. Formal "você" register — professional but not stiff.
- **Headlines are short and conceptual**, never feature-listy: *"Proteção inteligente para decisões importantes."* / *"Seguro é consequência. Estratégia vem primeiro."*
- **Vocabulary shift**: say *risco, estratégia, exposição, continuidade* instead of *apólice, cobertura, preço* wherever possible — this is the single biggest lever separating Neguebe from a generic corretora.
- **Sentence case for body copy; UPPERCASE reserved for short labels/tags/nav** (e.g. "GESTÃO DE RISCOS" as a category tag, never as a paragraph).
- **No emoji** — not used anywhere in brand voice or UI.
- **CTAs are consultive, not transactional**: "Falar com um especialista" / "Avaliar meus riscos" / "Quero proteger minha empresa" — never a bare "Comprar" or "Chamar no WhatsApp."
- **Testimonials follow problem → solution → result**, never generic praise ("Excelente empresa!!!" is explicitly out).
- **WhatsApp opening line is consultive**: greets by name, identifies the specialist, states next step — not a canned auto-reply tone.

## Visual foundations
- **Color**: Navy (#072736) is the structural/authority color — ~60–70% of any composition (text, headers, dark sections). Amber (#DF8F1D/#AE6E1B) is a sparing highlight for value/premium moments (numbers, key stats) — 5–10% max, never a dominant fill. Green (#008560) signals growth/positive status, used moderately. Digital blue (#1479C9) is the interactive/tech accent — links, secondary CTAs, chart accents. Mint (#8bffd0) is a rare light accent lifted straight from the logo's gradient, for graphic-line treatments only (never body text or large fills).
- **Type**: Poppins (headings/display, weights 700–800) paired with Inter (body/product UI, 400–600) — a geometric, confident display face over a neutral workhorse body face, matching the PDF's own type spec ("moderna, elegante, fácil leitura").
- **Backgrounds**: mostly flat navy or white/off-white — no photography backgrounds behind text, no busy textures. The one recurring graphic motif is the **mountain line** (thin ascending/descending polylines in mint/amber over navy) — an abstract echo of the shield's interior graphic, used as a section divider or hero backdrop accent, never as decoration for its own sake.
- **Gradients**: sophisticated and narrow — navy→navy-deep, or navy→dark green. Never neon, never multi-hue rainbow.
- **Photography** (not sourced yet — see Caveats): documentary/editorial, real people and real operations (warehouses, machinery, executive meetings), natural/lateral light, neutral-to-slightly-cool color grade. Explicitly avoid stock-photo insurance tropes: handshakes, families smiling at a house, agents posing with crossed arms.
- **Illustration**: 2D geometric + outline only; reserve any 3D treatment for rare institutional campaign moments, not the everyday system.
- **Borders/radius**: inputs 10px, buttons 10–12px, cards 16px, modals 20px, large containers 24px — consistently rounded but never pill-shaped or "friendly-app" round. Corporate, not playful.
- **Shadows**: extremely discrete — `0 8px 30px rgba(7,39,54,.08)`. No heavy black shadows, no glow/neon effects.
- **Cards**: white fill, 1px hairline border (`--color-border`), 16px radius, the discrete shadow above, 24px internal padding. No colored left-border accent strip.
- **Hover/press**: buttons scale to 0.97 on press (no color-darkening trick); links shift from digital blue to navy on hover. No bounce/elastic easing anywhere — `cubic-bezier(.4,0,.2,1)`, 120–200ms, calm and fast.
- **Spacing**: 8px base scale (4→128). Desktop sections run 96–128px vertical padding for a premium, uncluttered feel; 48–64px on mobile.
- **Grid**: 12-column desktop (1200–1280px container, 24px gap), 8-column tablet, 4-column mobile.
- **Transparency/blur**: not used — the system stays solid and legible rather than glassy.

## Iconography
- No icon font or SVG sprite was supplied in source materials. `components/core/Icon.jsx` implements a small curated outline set (24×24 grid, 1.75px stroke, rounded joins — geometrically close to Lucide/Feather) covering the glyphs the UI kits actually use (shield, chevrons, check, x, arrow, message-circle, plus/minus, trending-up, building, alert-triangle, file-text). **Flagging this as a substitution**: if Neguebe has or commissions a real icon set (especially the product-line family the brief calls for — auto/residential/empresarial/vida/saúde/etc. — and segment icons for caminhão/agro/indústria/logística), swap it in and this file is the only place that needs updating.
- No emoji, no unicode-glyph icons anywhere in the system.

## Caveats — please help me iterate
1. **No real photography was provided.** Every UI kit currently uses `<image-slot>` placeholders where the brief calls for documentary/editorial photography (executive meetings, industrial sites, real operations). Please share approved photography (or stock licenses) so these can be filled in — this is the single highest-leverage gap versus a generic insurance site.
2. **No product icon family exists yet** (auto, residencial, empresarial, vida, saúde, etc. from the brief's section 29–30). The current Icon.jsx only covers generic UI glyphs. Commissioning this family is the next highest-value addition — it's the brief's own recommended differentiator.
3. **Colors reconcile two sources**: the official PDF's exact HEX values are used for navy/amber/green; the extended neutrals, digital blue, and semantic colors come from the strategic brief since the PDF doesn't specify them. Flag if you'd rather source those from another existing property (app, CRM, etc.).
4. **No codebase/Figma was attached** — nothing here recreates an existing screen; everything is originated from the brand fundamentals above. If Neguebe has an existing site or app, attach it and I'll reconcile this system against the real UI.
