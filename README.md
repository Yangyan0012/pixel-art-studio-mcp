# IndieLord Pixel Art Studio MCP (PixelCore)

**Pixel art made with care, not chance — crisp layered drawing, smooth animation, and surgical edits down to a single pixel. Built for AI agents, ready for Aseprite.**

PixelCore contains **zero diffusion models and zero image-generation neural networks**. It is a deterministic, pure-code cloud pixel-art studio where your LLM directly authors every layer, silhouette, pixel cluster, hue-shifted color ramp, shading pass, and animation frame — then inspects the rendered pixels visually and refines them by hand.

|  | Black-box diffusion generators | Desktop editor wrappers (MCP bridges) | **PixelCore Studio** | 
| ----- | ----- | ----- | ----- | 
| **How pixels are made** | Neural diffusion / downscaled noise | Low-level GUI clicks (draw pixel, move cel) | **100% deterministic pixel engine** driven directly by the LLM's coordinates, shapes, grids, and shading rules | 
| **Who is the operator?** | Nobody: one prompt in, one baked image out | A human-style editor remote-controlled by the AI | **The AI, by design** | 
| **What the AI controls** | Only the prompt text | Fragile cursor actions | Planning, layered scene specs, surgical edits, visual review, rollback, and native export | 
| **How it guides the AI** | Hidden model weights; zero control | No guidance at all | Built-in scale, palette, lighting, and visual diagnostics — final creative choice stays 100% with the AI | 
| **Fixing a mistake** | Re-roll and hope | Redraw blindly by guessing coordinates | Patch only the broken region, pixel grid, or layer; everything else stays pixel-identical | 
| **Can the AI see its work?** | No | Only if it remembers to render a preview | Yes — built-in `1x–12x` visual diagnostics and pixel-diff inspection | 
| **Quality control** | None | Shallow, opt-in checks | Built-in visual, motion, and loop-seam verification catches real defects before export | 
| **Setup** | None | Install an editor and local server on your PC | **None — hosted in the cloud** |

## What the studio excels at.

* **Hallucination-free surgical editing (visual selection or prompt):** Select an area directly on the image in **Antigravity**, circle a spot on a screenshot, or describe the change in a prompt — PixelCore patches **only those exact pixels** while locking every untouched pixel, layer, and animation frame with zero collateral drift. When needed, the AI can inspect the exact pixel grid of any area and tweak individual pixels one by one.

* **Native Aseprite editing & game-ready exports:** Export editable multi-layer, animated **`.aseprite` / `.ase`** files so you can open and keep editing your art directly in **Aseprite**, alongside **GIF89a**, **APNG**, **FLC/FLI**, **Sprite Sheet PNG + JSON Atlas**, **Aseprite JSON**, and lossless **PNG / BMP / TGA / QOI / ICO / PCX**.

* **Scale-aware pixel craft (`16–32`, `48–80`, `96–160`, `160+ px`):** On-demand, zero-prose proportion, lighting, palette, and animation-timing specs across retro 8-bit/GBC sprites, top-down & isometric worlds, arcade fighters, and multi-material scenes.

* **Seamless scene extension & animation:** Preserve existing pixels and frames intact while expanding a scene with new layers, characters, and smooth looping motion.

* **Clean, flicker-free motion & natural depth:** Automatic 2.5D depth sorting, surface-darkening shadows, seamless loop math, and revision rollback without noisy pixel boiling.

* **Flexible palette & fair session pricing:** Lock a strict retro palette or grow cleanly within a color budget; visual inspection and polish passes stay lightweight inside each session.

## Why pixel art is uniquely hard for AI

In a high-resolution 2D illustration, ten slightly off pixels barely matter. In a small sprite or animation, **two misplaced pixels can ruin a face, make a foot float, or break the loop.**

## Honest Expectations & Model Note

PixelCore does not promise flawless one-shot generation — like any real art studio, great pixel art takes a pass or two of visual review and refinement. What it gives you is genuine pixel-level control without diffusion guesswork, plus smooth, seamless animation tools. Final art quality scales directly with the model driving it; PixelCore works with any MCP-compatible client, and performs best with **Neon**, **Hydrogen**, and **Carbon** models in **Antigravity**.

## Try asking your AI

### Quick Sprites & Icons (`16–32 px` — **Antigravity** with **Neon** / **Hydrogen**)

* *"Draw a 16×16 glowing crystal health potion icon with a 4-frame sparkle loop (max 6 colors, zero AA) and export as GIF and PNG."*

* *"Create a 24×24 8-bit chibi cave explorer holding a flickering torch with a 4-frame walk cycle (max 8 colors) as a sprite sheet and `.aseprite` file."*

### Characters & Isometric Props (`32–64 px` — **Antigravity** with **Hydrogen** / **Carbon**)

* *"Draw a 32×32 2:1 isometric cozy mushroom cottage with gently rising chimney smoke and export as `.aseprite` and GIF."*

* *"Create a 64×64 16-bit hooded adventurer with a 6-frame breathing and fluttering scarf idle loop as a sprite sheet."*

### Animated Scenes & Loops (`128–192 px` — **Antigravity** with **Carbon**)

* *"Build an animated 160×90 rain-soaked street noodle stall at night with warm lantern glow, subtle puddle reflections, and a seamless rain loop."*

* *"Animate a 192×108 cozy autumn lighthouse overlooking a rocky cove with slow-drifting clouds, a sweeping beam, and gentle waves."*

## Connect via MCP

* **Apify Store:** https://apify.com/indielord/pixel-art-studio-mcp

* **MCP Endpoint:** `https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp`



---

## Quick Connect (Hosted MCP)

No local installation required. Connect your MCP client directly to the hosted Streamable HTTP endpoint:

- **MCP Server URL:** `https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp`
- **Apify Store & Docs:** https://apify.com/indielord/pixel-art-studio-mcp
- **Official MCP Registry:** `io.github.Yangyan0012/pixel-art-studio-mcp`

### Claude (Custom Connector)
Go to **Connectors → Add → Add custom connector**, enter `IndieLord Pixel Art Studio`, paste `https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp`, and sign in with Apify OAuth.

### ChatGPT (Custom MCP)
Go to **Plugins → + → Add custom MCP server**, paste `https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp`, and authenticate with Apify OAuth.

### Antigravity (App, CLI, IDE)
Install the plugin straight from this repository:
```bash
agy plugin install https://github.com/Yangyan0012/pixel-art-studio-mcp
```
Then open **Customizations → Installed**, select **PixelCore** and sign in with Apify OAuth. If your setup cannot use OAuth, add the server manually to `~/.gemini/config/mcp_config.json` with an optional `Authorization: Bearer <APIFY_TOKEN>` header:
```json
{
  "mcpServers": {
    "pixelcore": {
      "serverUrl": "https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

### Cursor / VS Code / Generic MCP (`mcp.json`)
```json
{
  "mcpServers": {
    "pixel-art-studio": {
      "url": "https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp"
    }
  }
}
```
*(Authenticate via Apify OAuth when prompted, or pass an optional `Authorization: Bearer <APIFY_TOKEN>` header if your client does not support OAuth.)*

---

*This repository is the public documentation and showcase for the hosted IndieLord Pixel Art Studio MCP server. Source code is hosted privately on Apify. See the [Privacy Policy](./PRIVACY.md) for data handling details.*
