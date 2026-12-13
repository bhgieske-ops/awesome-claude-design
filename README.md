

<a href="https://github.com/VoltAgent/voltagent">
<img width="1500"  alt="claude-design" src="https://github.com/user-attachments/assets/c679bd35-ba7e-4d6f-834d-3f4b6e5a35e4" />
</a>

<br/>
<br/>


<div align="center">
    <strong>A collection of ready-to-use <code>DESIGN.md</code> files that Claude Design expands into a full UI scaffold with one drop.</strong>
    <br />
    <br />

</div>

<div align="center">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![DESIGN.md Count](https://img.shields.io/badge/DESIGN.md%20count-68-10b981?style=classic)
[![Last Update](https://img.shields.io/github/last-commit/VoltAgent/awesome-claude-design?label=Last%20update&style=classic)](https://github.com/VoltAgent/awesome-claude-design)
[![Discord](https://img.shields.io/discord/1361559153780195478.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://s.voltagent.dev/discord)

</div>
</div>


# Awesome Claude Design

Upload any `DESIGN.md` to Claude Design and it scaffolds a full design system (colors, type, components, preview cards, and a working UI kit) in a single shot. 

Skip the blank-page design brief, grab a design system inspiration that matches the feel you want, and let Claude Design do the scaffolding.


<br/>

<a href="https://launchkit.getdesign.md/">
<img src="https://cdn.voltagent.dev/awesome-repo/launchkit-banner-3.png" alt="launchkit"  /><br/>
</a>

<br/>


## What is Claude Design?

[Claude Design](https://claude.ai/design) is Anthropic's new design-focused workspace. Instead of generating one-off screens in a chat window, it holds a persistent **design system** for your project: tokens, components, and preview assets you can actually ship, not just swatches in a chat window.

You give it a starting point (an aesthetic, a vibe, or a `DESIGN.md`), and it scaffolds the system: color tokens, type scale, buttons, cards, nav, and a working UI kit. The output lands in the project's Design System review tab, organized and inspectable, so every new screen you request stays on-system.

## What is DESIGN.md?

[`DESIGN.md`](https://getdesign.md/what-is-design-md) is a single plain-text markdown file that describes a brand's visual language in a format AI agents can actually act on. The concept was first introduced by Google Stitch and built into a real, comparable collection by at 🎨[**getdesign.md**](https://getdesign.md/). 

> The core idea: keep **token, rule, and rationale in the same file**. A Figma export tells you *what* to use but skips *why*. A brand guideline PDF talks to humans ("approachable yet premium") but is too loose for an agent. `DESIGN.md` sits in the middle. Specific enough for the agent to make its next decision, and carrying the *why* so it can stay on-system when it hits a case the file never covered.

| File | Who reads it | What it defines |
|------|-------------|-----------------|
| `AGENTS.md` | Coding agents | How to build the project |
| `DESIGN.md` | Design agents (Claude Design, Stitch …) | How the project should look and feel |

Claude Design can use `DESIGN.md` as its source of truth. Hand it one, and the full starter package falls out the other side.

## How it works



1. Pick a design system inspiration from the list below, click through to its preview page to inspect the system in detail, then download its `DESIGN.md`.
2. Open [Claude Design](https://claude.ai/design). You've got **two ways** to feed it the file:

### Option A. Start from a design system

   Go to [claude.ai/design/#org](https://claude.ai/design/#org), click **Create new design system**, and on the *Set up your design system* screen, upload the `DESIGN.md` under **Add assets**.

![setup-a](https://github.com/user-attachments/assets/93846ec2-c159-4459-b434-8acb7ac5fcfe)


<br/>

### Option B. Start from a prototype
   Go to dashboard, create a new prototype, attach the `DESIGN.md` in the chat, and type: **"Create a design system from this DESIGN.md"**


<img width="848" height="480" alt="option-b" src="https://github.com/user-attachments/assets/c7e3c22c-fd3d-41a2-a6d0-1a50b40e22c9" />




Either way, Claude produces a full starter package in minutes:

- `README.md` with brand context, voice, and visual foundations
- `colors_and_type.css` with CSS variables, type scale, utility classes
- Google Fonts substitutes when the brand font is proprietary
- `preview/` cards for colors, type, spacing, components, and brand
- A working UI kit (`index.html` + components) applying the system to a real marketing page
- `SKILL.md`, a portable skill file for future projects

One markdown file → production-ready design package. No boilerplate, no manual setup.


## Collection

### AI & LLM Platforms

- [**Claude**](design-md/claude/DESIGN.md) - Anthropic's AI assistant. Warm terracotta accent, clean editorial layout
- [**Cohere**](design-md/cohere/DESIGN.md) - Enterprise AI platform. Vibrant gradients, data-rich dashboard aesthetic
- [**ElevenLabs**](design-md/elevenlabs/DESIGN.md) - AI voice platform. Dark cinematic UI, audio-waveform aesthetics
- [**Minimax**](design-md/minimax/DESIGN.md) - AI model provider. Bold dark interface with neon accents
- [**Mistral AI**](design-md/mistral.ai/DESIGN.md) - Open-weight LLM provider. French-engineered minimalism, purple-toned
- [**Ollama**](design-md/ollama/DESIGN.md) - Run LLMs locally. Terminal-first, monochrome simplicity
- [**OpenCode AI**](design-md/opencode.ai/DESIGN.md) - AI coding platform. Developer-centric dark theme
- [**Replicate**](design-md/replicate/DESIGN.md) - Run ML models via API. Clean white canvas, code-forward
- [**RunwayML**](design-md/runwayml/DESIGN.md) - AI video generation. Cinematic dark UI, media-rich layout
- [**Together AI**](design-md/together.ai/DESIGN.md) - Open-source AI infrastructure. Technical, blueprint-style design
- [**VoltAgent**](design-md/voltagent/DESIGN.md) - AI agent framework. Void-black canvas, emerald accent, terminal-native
- [**xAI**](design-md/x.ai/DESIGN.md) - Elon Musk's AI lab. Stark monochrome, futuristic minimalism

### Developer Tools & IDEs

- [**Cursor**](design-md/cursor/DESIGN.md) - AI-first code editor. Sleek dark interface, gradient accents
- [**Expo**](design-md/expo/DESIGN.md) - React Native platform. Dark theme, tight letter-spacing, code-centric
- [**Lovable**](design-md/lovable/DESIGN.md) - AI full-stack builder. Playful gradients, friendly dev aesthetic
- [**Raycast**](design-md/raycast/DESIGN.md) - Productivity launcher. Sleek dark chrome, vibrant gradient accents
- [**Superhuman**](design-md/superhuman/DESIGN.md) - Fast email client. Premium dark UI, keyboard-first, purple glow
- [**Vercel**](design-md/vercel/DESIGN.md) - Frontend deployment platform. Black and white precision, Geist font
- [**Warp**](design-md/warp/DESIGN.md) - Modern terminal. Dark IDE-like interface, block-based command UI

### Backend, Database & DevOps

- [**ClickHouse**](design-md/clickhouse/DESIGN.md) - Fast analytics database. Yellow-accented, technical documentation style
- [**Composio**](design-md/composio/DESIGN.md) - Tool integration platform. Modern dark with colorful integration icons
- [**HashiCorp**](design-md/hashicorp/DESIGN.md) - Infrastructure automation. Enterprise-clean, black and white
- [**MongoDB**](design-md/mongodb/DESIGN.md) - Document database. Green leaf branding, developer documentation focus
- [**PostHog**](design-md/posthog/DESIGN.md) - Product analytics. Playful hedgehog branding, developer-friendly dark UI
- [**Sanity**](design-md/sanity/DESIGN.md) - Headless CMS. Red accent, content-first editorial layout
- [**Sentry**](design-md/sentry/DESIGN.md) - Error monitoring. Dark dashboard, data-dense, pink-purple accent
- [**Supabase**](design-md/supabase/DESIGN.md) - Open-source Firebase alternative. Dark emerald theme, code-first

### Productivity & SaaS

- [**Cal.com**](design-md/cal/DESIGN.md) - Open-source scheduling. Clean neutral UI, developer-oriented simplicity
- [**Intercom**](design-md/intercom/DESIGN.md) - Customer messaging. Friendly blue palette, conversational UI patterns
- [**Linear**](design-md/linear.app/DESIGN.md) - Project management for engineers. Ultra-minimal, precise, purple accent
- [**Mintlify**](design-md/mintlify/DESIGN.md) - Documentation platform. Clean, green-accented, reading-optimized
- [**Notion**](design-md/notion/DESIGN.md) - All-in-one workspace. Warm minimalism, serif headings, soft surfaces
- [**Resend**](design-md/resend/DESIGN.md) - Email API for developers. Minimal dark theme, monospace accents
- [**Zapier**](design-md/zapier/DESIGN.md) - Automation platform. Warm orange, friendly illustration-driven

### Design & Creative Tools

- [**Airtable**](design-md/airtable/DESIGN.md) - Spreadsheet-database hybrid. Colorful, friendly, structured data aesthetic
- [**Clay**](design-md/clay/DESIGN.md) - Creative agency. Organic shapes, soft gradients, art-directed layout
- [**Figma**](design-md/figma/DESIGN.md) - Collaborative design tool. Vibrant multi-color, playful yet professional
- [**Framer**](design-md/framer/DESIGN.md) - Website builder. Bold black and blue, motion-first, design-forward
- [**Miro**](design-md/miro/DESIGN.md) - Visual collaboration. Bright yellow accent, infinite canvas aesthetic
- [**Webflow**](design-md/webflow/DESIGN.md) - Visual web builder. Blue-accented, polished marketing site aesthetic

### Fintech & Crypto

- [**Binance**](design-md/binance/DESIGN.md) - Crypto exchange. Bold Binance Yellow on monochrome, trading-floor urgency
- [**Coinbase**](design-md/coinbase/DESIGN.md) - Crypto exchange. Clean blue identity, trust-focused, institutional feel
- [**Kraken**](design-md/kraken/DESIGN.md) - Crypto trading platform. Purple-accented dark UI, data-dense dashboards
- [**Mastercard**](design-md/mastercard/DESIGN.md) - Global payments network. Warm cream canvas, orbital pill shapes, editorial warmth
- [**Revolut**](design-md/revolut/DESIGN.md) - Digital banking. Sleek dark interface, gradient cards, fintech precision
- [**Stripe**](design-md/stripe/DESIGN.md) - Payment infrastructure. Signature purple gradients, weight-300 elegance
- [**Wise**](design-md/wise/DESIGN.md) - International money transfer. Bright green accent, friendly and clear

### E-commerce & Retail

- [**Airbnb**](design-md/airbnb/DESIGN.md) - Travel marketplace. Warm coral accent, photography-driven, rounded UI
- [**Meta**](design-md/meta/DESIGN.md) - Tech retail store. Photography-first, binary light/dark surfaces, Meta Blue CTAs
- [**Nike**](design-md/nike/DESIGN.md) - Athletic retail. Monochrome UI, massive uppercase Futura, full-bleed photography
- [**Shopify**](design-md/shopify/DESIGN.md) - E-commerce platform. Dark-first cinematic, neon green accent, ultra-light display type

### Media & Consumer Tech

- [**Apple**](design-md/apple/DESIGN.md) - Consumer electronics. Premium white space, SF Pro, cinematic imagery
- [**IBM**](design-md/ibm/DESIGN.md) - Enterprise technology. Carbon design system, structured blue palette
- [**NVIDIA**](design-md/nvidia/DESIGN.md) - GPU computing. Green-black energy, technical power aesthetic
- [**Pinterest**](design-md/pinterest/DESIGN.md) - Visual discovery platform. Red accent, masonry grid, image-first
- [**PlayStation**](design-md/playstation/DESIGN.md) - Gaming console retail. Three-surface channel layout, cyan hover-scale interaction
- [**SpaceX**](design-md/spacex/DESIGN.md) - Space technology. Stark black and white, full-bleed imagery, futuristic
- [**Spotify**](design-md/spotify/DESIGN.md) - Music streaming. Vibrant green on dark, bold type, album-art-driven
- [**The Verge**](design-md/theverge/DESIGN.md) - Tech editorial media. Acid-mint and ultraviolet accents, Manuka display type
- [**Uber**](design-md/uber/DESIGN.md) - Mobility platform. Bold black and white, tight type, urban energy
- [**Vodafone**](design-md/vodafone/DESIGN.md) - Global telecom brand. Monumental uppercase display, Vodafone Red chapter bands
- [**WIRED**](design-md/wired/DESIGN.md) - Tech magazine. Paper-white broadsheet density, custom serif, ink-blue links

### Automotive

- [**BMW**](design-md/bmw/DESIGN.md) - Luxury automotive. Dark premium surfaces, precise German engineering aesthetic
- [**Bugatti**](design-md/bugatti/DESIGN.md) - Luxury hypercar. Cinema-black canvas, monochrome austerity, monumental display type
- [**Ferrari**](design-md/ferrari/DESIGN.md) - Luxury automotive. Chiaroscuro black-white editorial, Ferrari Red with extreme sparseness
- [**Lamborghini**](design-md/lamborghini/DESIGN.md) - Luxury automotive. True black cathedral, gold accent, LamboType custom Neo-Grotesk
- [**Renault**](design-md/renault/DESIGN.md) - French automotive. Vivid aurora gradients, NouvelR proprietary typeface, zero-radius buttons
- [**Tesla**](design-md/tesla/DESIGN.md) - Electric vehicles. Radical subtraction, cinematic full-viewport photography, Universal Sans


## What Claude produces from a DESIGN.md

Each file gives Claude enough structured context to generate a complete, opinionated system, not a loose color grab. The 9 sections every `DESIGN.md` follows:

| # | Section | What Claude reads it for |
|---|---------|--------------------------|
| 1 | Visual Theme & Atmosphere | Setting tone, density, and mood of the scaffold |
| 2 | Color Palette & Roles | Emitting CSS variables with semantic names + hex |
| 3 | Typography Rules | Building the type scale and picking Google Fonts fallbacks |
| 4 | Component Stylings | Generating buttons, inputs, cards, nav with states |
| 5 | Layout Principles | Spacing scale, grid, whitespace rhythm |
| 6 | Depth & Elevation | Shadow tokens and surface hierarchy |
| 7 | Do's and Don'ts | Guardrails Claude respects when generating new screens |
| 8 | Responsive Behavior | Breakpoints, touch targets, collapse behavior |
| 9 | Agent Prompt Guide | Reusable prompts Claude embeds into the generated `SKILL.md` |

## Tips for getting better output

- **Start in a fresh project.** Claude Design anchors the system to the project it was scaffolded in. Mixing brands mid-project muddles the tokens.
- **Keep asking for screens.** Once the system is scaffolded, prompts like *"now build a pricing page"* or *"add an empty state"* stay on-brand automatically.
- **Request variants.** Ask for light/dark, compact/comfortable, or marketing/app variants. Claude branches cleanly from the base tokens.
- **Export the `SKILL.md`.** Save it to your own skills folder and you can re-summon the same aesthetic in any future Claude project without re-uploading.



## License & disclaimer

The repository itself is MIT licensed, see [LICENSE](LICENSE).

The `DESIGN.md` files linked from this repo are **curated starting points inspired by publicly observable design patterns** on the referenced websites. They are not official design systems and are not affiliated with, endorsed by, or sponsored by the companies named. All trademarks, brand names, logos, and proprietary typefaces belong to their respective owners, and this repo makes no claim of ownership over any brand's visual identity.

These documents exist for educational and development purposes — to give AI agents like Claude Design enough structured context to generate consistent UI. Users are responsible for ensuring their own downstream usage complies with the trademark, copyright, and brand-usage policies of the originating companies. When in doubt, use a `DESIGN.md` as inspiration for an original system rather than a 1:1 clone.
