# MUSE — Creative Director Profile for Hermes Agent + ComfyUI

A three-layer creative direction system that turns Hermes Agent into an autonomous brand creative director with local image generation via ComfyUI.

## Architecture

```
~/.hermes/
├── SOUL.md                          ← MUSE identity (slot #1, every session)
├── config.yaml                      ← MCP servers, custom personalities
├── skills/
│   └── creative/
│       └── brand-creative/
│           └── SKILL.md             ← Procedural creative + ComfyUI workflows
└── .env                             ← API keys

~/comfyui-mcp-server/                ← ComfyUI MCP bridge
├── workflows/                       ← Your exported workflow JSONs (API format)
│   ├── brand-hero.json              ← Hero image generation
│   ├── brand-texture.json           ← Pattern/texture generation
│   ├── brand-social.json            ← Social media asset generation
│   └── ...
└── ...

~/projects/brand-name/               ← Per-brand project directory
├── AGENTS.md                        ← Brand-specific context (loaded per project)
└── brand-assets/                    ← Generated outputs
```

**How the layers interact:**
- `SOUL.md` is the creative director's mind — stable across all brands
- `AGENTS.md` is the brief — different for every brand engagement
- `brand-creative/SKILL.md` is the process — workflows including ComfyUI prompt engineering
- ComfyUI MCP is the production pipeline — Hermes reasons about strategy, constructs prompts, and sends them to ComfyUI for generation

## Installation

### 1. Install MUSE Identity

```bash
cp SOUL.md ~/.hermes/SOUL.md
```

### 2. Install the Brand Creative Skill

```bash
mkdir -p ~/.hermes/skills/creative/brand-creative
cp brand-creative/SKILL.md ~/.hermes/skills/creative/brand-creative/SKILL.md
```

### 3. Set Up ComfyUI MCP Server

Prerequisite: ComfyUI must be running locally (default `http://127.0.0.1:8188`).

```bash
# Install the MCP server
git clone https://github.com/joenorton/comfyui-mcp-server.git ~/comfyui-mcp-server
cd ~/comfyui-mcp-server
pip install -r requirements.txt

# Export your best workflows from ComfyUI in API format:
# ComfyUI > Settings > Enable Dev Mode > Save (API Format)
# Place the exported JSONs in ~/comfyui-mcp-server/workflows/
```

### 4. Merge Config

Open `~/.hermes/config.yaml` and add the sections from `config-additions.yaml`:
- The `mcp_servers.comfyui` block (update paths to match your setup)
- The `agent.personalities` block (5 creative modes)

### 5. Set Up a Brand Project

```bash
mkdir -p ~/projects/brand-name && cd ~/projects/brand-name
cp /path/to/AGENTS.md.template ./AGENTS.md
# Fill in your brand's DNA — see AGENTS.md.example-nous for reference
```

### 6. Launch

```bash
cd ~/projects/brand-name
hermes chat --toolsets "web,terminal,file,image_gen,vision,skills,browser"
```

Hermes will auto-discover the ComfyUI MCP tools and the brand context from AGENTS.md.

## Personality Modes

```
/personality muse         # Full creative director (default via SOUL.md)
/personality copywriter   # Pure brand copywriting
/personality visualist    # Rapid visual exploration via ComfyUI (3-5 variants)
/personality strategist   # Brand strategy, no visual output
/personality promptsmith  # Diffusion prompt engineering specialist
```

## Usage Examples

```
# Full creative direction — strategy to generated assets
> Design the complete visual identity for [brand]. Start by interrogating the brief.

# Generate brand imagery via ComfyUI
> Generate a hero image for our landing page. Dark, editorial, using our brand palette.

# Rapid visual exploration
/personality visualist
> Give me 5 variations of our announcement card visual. Push the aesthetic boundaries.

# Prompt engineering
/personality promptsmith
> Translate our brand visual system into a reusable ComfyUI prompt template.

# Brand strategy
/personality strategist
> Our positioning is too broad. Help me narrow the audience definition.

# Campaign with generated assets
/personality muse
> Build a launch campaign for our new product. Include generated hero visuals.
```

## Workflow Templates for ComfyUI

For maximum quality, export specialized workflows from ComfyUI and place them in the MCP server's `workflows/` directory. Recommended workflows:

| Workflow | Purpose | Key Nodes |
|----------|---------|-----------|
| `brand-hero.json` | Hero images, key visuals | KSampler + brand LoRA + upscale |
| `brand-texture.json` | Seamless patterns/textures | Tiled VAE + pattern conditioning |
| `brand-social.json` | Social media assets at platform dimensions | Resolution conditioning + CLIP |
| `brand-img2img.json` | Style transfer from reference images | img2img + IPAdapter |
| `brand-controlnet.json` | Composition-controlled generation | ControlNet (canny) + brand prompt |
| `brand-upscale.json` | Print-ready upscaling | 4x upscaler + detail restoration |

Hermes will auto-discover these as MCP tools and select the appropriate workflow based on the creative brief.

## Tips for Maximum Quality

1. **The AGENTS.md determines image quality more than the model.** A vague brief produces vague prompts produces generic images. Spend time on the visual system section — the generation prompt templates, anti-references, and texture/materiality definitions directly translate into ComfyUI prompt quality.

2. **Train or find brand-specific LoRAs.** A fine-tuned LoRA on your brand's visual language (e.g., trained on 50-100 images that represent the desired aesthetic) will produce dramatically more consistent results than prompt engineering alone. Reference the LoRA in your workflow JSONs.

3. **Log everything.** The skill instructs Hermes to record prompts, seeds, and parameters for every generation. This makes your visual system reproducible and refinable. Store logs alongside the generated assets.

4. **Composite, do not publish raw.** ComfyUI output is a raw ingredient, not a finished asset. Layer typography, apply brand color overlays, add grain textures, and compose multiple generations. Use Hermes's terminal tools to run ImageMagick or Python PIL/Pillow for post-processing.

5. **Use negative prompts aggressively.** Your brand's anti-references (from AGENTS.md) translate directly into negative prompts. "No Canva-template energy" becomes "clip art, generic, template, stock photo, corporate, clean minimalist" in the negative prompt. This is half the quality equation.
