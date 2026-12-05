# IndieLord Pixel Art Studio MCP (PixelCore)

**PixelCore doesn't generate images for AI. It gives AI a studio in which it can become an artist.**

PixelCore does **not** generate images on its own. It gives your AI a complete cloud pixel-art workspace where the agent holds **full creative control** over planning, drawing, animation, visual review, and export.
 
| | Black-box image generators | Desktop editor wrappers (MCP bridges) | **PixelCore Studio** |
|---|---|---|---|
| **Who is the operator?** | Nobody: one prompt in, one baked image out | A human-style editor remote-controlled by the AI | **The AI, by design** |
| **What the AI controls** | Only the prompt text | Low-level clicks (draw pixel, move cel) | Planning, layered scene specs, surgical edits, visual review, rollback, and export |
| **How it guides the AI** | Hidden model weights; zero control | No guidance at all | Whispers optional studio controls as needed; final creative choice stays 100% with the AI |
| **Fixing a mistake** | Re-roll and hope | Redraw blindly by guessing coordinates | Patch only the broken region or layer; everything else stays untouched |
| **Can the AI see its work?** | No | Only if it remembers to render a preview | Yes — the studio shows native and zoomed renders and verifies fixes before export |
| **Quality control** | None | Shallow, opt-in checks | Built-in visual, motion, and loop verification catches real defects before shipping; optional certified mode locks each stage |
| **Setup** | None | Install an editor and local server on your PC | **None — hosted in the cloud** |

---

## What the studio excels at

* **Full AI authorship, zero black-box generation:** Nothing is auto-generated behind the agent's back — every layer, color, stroke, and frame is authored and understood by the AI itself.
* **Seamless scene extension & animation:** Take an existing animated pixel-art scene, preserve its original pixels intact, and expand it into a wider world with new characters and stories.
* **Clean, flicker-free character volume:** Author expressive characters and creatures at higher resolutions with crisp shading and smooth motion — without noisy pixel boiling.
* **Natural depth and shadows:** Automatic 2.5D depth sorting and surface-darkening shadows that ground trees, props, and characters without burying details underneath.
* **Flexible palette & creative freedom:** Work inside a strict locked palette or let the palette grow cleanly within a budget as a scene evolves — no rigid templates forcing one look.
* **Fair session pricing:** Early polish passes and visual inspection checks are included within each session so your agent can refine details without racking up surprise charges.
  
---

## Why pixel art is uniquely hard for AI

In a high-resolution 2D illustration, ten slightly off pixels barely matter. In a small sprite or animation, **two misplaced pixels can ruin a face, make a foot float, or break the loop.**

* **Black-box generators** output one flat image with messy colors and uneven pixel grids. Fixing a 2-pixel jitter on frame 3 means rolling the dice on the whole image again.
* **Desktop editor bridges** were designed for a human eye watching the screen. Plugging an AI into a human GUI leaves it half-blind without built-in visual feedback, loop verification, or safe rollback.

> PixelCore doesn't generate art *for* the AI, and it doesn't replace a desktop editor for a human artist. It gives an **AI agent** a real studio of its own — with full control and a quiet mentor at its elbow.

**Model note:** Because PixelCore is an actual studio rather than a black-box generator, the final art quality scales directly with the AI model driving it. Just like a pro brush in an artist's hand, pairing PixelCore with a capable multimodal model (able to inspect renders and iterate) delivers dramatically stronger results than small or non-vision models.

---

## Try asking your AI

* *"Build an animated 16-bit rain-soaked street noodle stall at night with warm lantern glow and subtle puddle reflections."*
* *"Create a 12-frame idle and sword-swing sprite sheet for a hooded pixel knight with a fluttering cape."*
* *"Animate a cozy autumn lighthouse overlooking a rocky cove with slow-drifting clouds and a gentle sweeping beam."*
* *"Expand my existing pixel-art boss arena into a looping panoramic banner while keeping every original pixel and animation frame intact."*

---

**Use it here:**
* Website: https://www.google.com/search?q=https://apify.com/indielord/pixel-art-studio-mcp
* Connect via MCP: https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp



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
