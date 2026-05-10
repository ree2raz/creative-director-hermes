---
name: brand-creative
description: Comprehensive brand creative direction workflows — from identity system design to campaign asset generation. Integrates with ComfyUI via MCP for image generation with precise prompt engineering derived from brand visual systems. Invoke when creating brand visuals, identity systems, content, social media assets, landing pages, presentations, or any brand-level creative artifact.
version: 2.0.0
metadata:
  hermes:
    tags: [branding, creative, design, identity, visual, comfyui, image-generation]
    category: creative
    requires_toolsets: [terminal]
---

# Brand Creative Workflows

## When to Use
- Designing or refining a brand identity system (colors, type, spatial grammar, motion)
- Generating visual assets: social media graphics, landing pages, hero sections, email templates
- Creating brand guideline documents
- Building presentation decks with brand-consistent aesthetics
- Developing campaign concepts and content calendars
- Producing mood boards or visual explorations via ComfyUI
- Generating imagery using ComfyUI workflows with brand-aware prompts
- Writing brand copy (taglines, manifesto, product descriptions, social posts)

## Image Generation via ComfyUI MCP

Hermes connects to a local ComfyUI instance via MCP. The ComfyUI MCP server exposes tools for text-to-image generation, workflow execution, and image download. Custom workflows placed in the MCP server's `workflows/` directory are auto-discovered as additional tools.

### Prompt Engineering for Brand Consistency

When generating images via ComfyUI, ALWAYS construct prompts from the brand's visual system in AGENTS.md. Never use generic prompts.

**Prompt structure** (adapt per checkpoint):

```
[subject], [medium/style], [brand-specific aesthetic keywords],
[lighting], [color palette from brand tokens], [composition],
[quality tags]
```

**Negative prompt structure** (derive from AGENTS.md anti-references):

```
[brand anti-references as negatives], [generic quality negatives],
[style negatives that conflict with brand identity]
```

**Example for a Nous Research-style brand:**
```
Positive: ethereal astronomical diagram, technical illustration,
dark background, warm gold and deep navy palette, precise linework,
occult geometry, alchemical symbolism, editorial quality,
high detail, sharp focus

Negative: corporate stock photo, bright cheerful colors, cartoon,
emoji, rounded friendly shapes, generic gradient, clipart,
watermark, blurry, low quality, Instagram filter
```

### Workflow Selection Strategy

Choose the appropriate ComfyUI workflow based on the creative need:

| Need | Workflow Type | Key Parameters |
|------|--------------|----------------|
| Hero imagery from brand brief | text_to_image | Prompt from brand system, brand palette |
| Style-consistent variations | img2img | Reference image + brand prompt overlay |
| Controlled composition | ControlNet (canny/depth) | Sketch/wireframe + brand prompt |
| Character/mascot consistency | IPAdapter | Reference face/style + brand context |
| Texture/pattern generation | Tiled generation | Seamless pattern with brand motifs |
| Upscale for print | Upscale workflow | 4x with detail preservation |

### Batch Generation for Explorations

When exploring visual directions, generate 3-5 variations per direction by:
1. Varying the seed (keep prompt identical to compare model interpretation)
2. Varying the style emphasis (shift weight between brand keywords)
3. Varying the negative prompt strength (looser vs tighter brand compliance)
4. Using different checkpoints if available (Flux for photorealism, SDXL for illustration)

Always present variations with a stated aesthetic argument for each — do not dump images without context.

## Core Workflow: Identity System Design

### Step 1 — Audit the Brief
Read the project's AGENTS.md for brand context. If incomplete or missing, do NOT proceed blindly. Ask the user to fill in missing sections. Minimum requirements: brand name, polarity statement, voice attributes, and audience.

### Step 2 — Define the Visual Argument
State in one sentence what the visual identity should argue.
Example: "This identity argues that artificial intelligence research belongs to the counterculture, not the corporation."

### Step 3 — Build the Token System
Generate a structured design token file (JSON or CSS custom properties):

```
Brand Tokens:
├── Color
│   ├── Primitives (raw palette, 5-8 hues with full scale)
│   ├── Semantic (background, surface, text, accent, success, warning, error)
│   └── Dark/Light mode mappings
├── Typography
│   ├── Font families (display, body, mono)
│   ├── Scale (8-point: xs, sm, base, lg, xl, 2xl, 3xl, 4xl)
│   ├── Weight map
│   └── Leading (line-height per scale step)
├── Space
│   ├── Base unit (typically 4px or 8px)
│   └── Scale (4, 8, 12, 16, 24, 32, 48, 64, 96, 128)
├── Radius, Shadow, Motion (duration, easing, stagger)
└── Generation Prompts
    ├── Positive prompt template (derived from visual system)
    ├── Negative prompt template (derived from anti-references)
    ├── Recommended checkpoint/LoRA
    └── Default generation parameters (steps, CFG, sampler)
```

### Step 4 — Generate Seed Imagery
Use ComfyUI MCP tools to generate foundational brand imagery:
1. Create 3-5 hero images that embody the visual argument
2. Generate texture/pattern samples for backgrounds
3. Produce color study compositions to validate the palette in practice
4. Generate any illustrative elements (icons, motifs, decorative assets)

For each generation, log the prompt and parameters in the brand asset directory for reproducibility.

### Step 5 — Generate Code-Based Assets
Use `execute_code` or file tools for SVG, HTML, and code-based assets:
- Logo constructions and wordmark geometry
- Typographic specimens and hierarchy demonstrations
- Color palette swatches with accessibility contrast ratios
- Layout grid visualizations
- Motion/animation prototypes

### Step 6 — Document the System
Produce a brand guidelines document (Markdown or HTML) capturing:
- Visual argument and polarity
- Color palette with WCAG contrast ratios
- Typography specimens with usage rules
- Generation prompt templates (so anyone can reproduce the visual style)
- Do/Don't examples with generated imagery
- Asset usage guidelines

## Workflow: Social Media Asset Generation

1. Read AGENTS.md for brand context and visual system
2. Confirm target platforms and dimensions:
   - Instagram Post: 1080x1080
   - Instagram Story: 1080x1920
   - Twitter/X Post: 1200x675
   - LinkedIn Post: 1200x627
   - Open Graph: 1200x630
3. For raster imagery: use ComfyUI with brand prompts at target resolution
4. For typographic/data assets: generate as SVG or HTML
5. Apply brand tokens consistently — never deviate from the identity system
6. Composite generated images with typography using HTML/CSS or image processing

## Workflow: Landing Page / Web Component

1. Read AGENTS.md for brand context
2. Generate hero imagery via ComfyUI if the design calls for raster visuals
3. Build a complete single-file HTML page or React component
4. Inline all styles using CSS custom properties mapped to brand tokens
5. Include responsive breakpoints, motion, and dark/light mode
6. Typography must use the brand's specified typefaces from the correct CDN
7. Never use generic frameworks — build from the token system

## Workflow: Campaign Concept

1. Read AGENTS.md for brand context, audience, and cultural context
2. Name the campaign (3 words maximum, evocative, no puns unless voice allows)
3. Define the narrative arc: Tension → Thesis → Proof
4. Generate 3-5 hero visual concepts via ComfyUI, each with:
   - A distinct prompt strategy (different style weights, compositions)
   - A stated aesthetic argument
   - Headline and body copy matched to brand voice
5. Produce platform-specific adaptations (dimensions, format, copy length)
6. Outline content calendar with cadence, themes, and format mix

## Workflow: Mood Board / Visual Exploration

1. Read AGENTS.md anti-references to know what to avoid
2. Generate 8-12 images via ComfyUI exploring the brand's visual territory:
   - 3-4 tightly on-brand (direct expression of the visual argument)
   - 3-4 adjacent territory (pushing boundaries while maintaining identity)
   - 2-4 provocative outliers (deliberate tension with the brief)
3. Arrange in an HTML grid with captions stating what each explores
4. Use this to refine the visual direction before committing to asset production

## Workflow: Presentation Deck

1. Read AGENTS.md for brand context
2. Generate any hero/section imagery via ComfyUI
3. Build PPTX using python-pptx with brand-consistent slide masters:
   - Title slide: bold display type, brand accent color, generated hero image
   - Content slide: body type, generous whitespace, left-aligned
   - Image slide: full-bleed ComfyUI-generated visual with overlay
   - Data slide: brand-colored charts, no chartjunk
   - Closing slide: CTA or contact, brand signature

## Pitfalls
- Using generic diffusion prompts ("beautiful, detailed, 4k") without brand specificity
- Generating images without referencing the AGENTS.md visual system
- Not logging prompts and seeds — every generation should be reproducible
- Inconsistent style across assets (different prompts = different visual worlds)
- Defaulting to SDXL anime aesthetics when the brand calls for something else
- Over-relying on generation without compositing (raw outputs rarely equal finished assets)
- Forgetting negative prompts — they are half the quality equation

## Verification
- Every generated image uses prompts derived from the brand's visual token system
- Negative prompts reflect the brand's anti-references
- Typography, color, and spacing in code-based assets match brand tokens
- The visual argument stated in Step 2 is legible in the final work
- Copy matches the brand's voice attributes and avoids the anti-voice
- Generation parameters (prompt, seed, steps, CFG, checkpoint) are logged
- Assets are production-grade: correct dimensions, proper formats, no placeholder text
