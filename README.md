# IndieLord Pixel Art Studio MCP 9.8 (PixelCore)

**PixelCore doesn't generate images for AI. It gives AI a studio in which it can become an artist.**

Scene planning, drawing, animation, visual review and export, all driven by the agent itself through MCP. No desktop software, no human at the mouse, no black-box image generator.

---

## The core idea: the AI has full control

Every other approach to "AI + pixel art" gives the agent only part of the job. Here the agent owns the **whole pipeline**: it decides, draws, looks at its own work, judges it, corrects it, and ships it.

| | Black-box image generators | Desktop editor wrappers (MCP bridges to traditional pixel editors) | **PixelCore Studio** |
|---|---|---|---|
| **Who is the "operator"?** | Nobody: one prompt in, one flat image out | A human-style editor remote-controlled by the AI | **The AI, by design** |
| **What the AI controls** | Only the prompt text | Low-level tool calls (draw pixel, draw line, move cel) | Planning, a declarative scene spec, surgical edits, review, rollback and export |
| **Fixing a mistake** | Re-roll and hope | Manually redraw by guessing coordinates | Patch exactly the broken region; everything else stays untouched |
| **Can the AI see its own work?** | No | Only if it remembers to render a preview | Yes, and the studio **requires** it (1×, zoomed, value/squint view, onion-skin, flicker diff) |
| **Quality control** | None | Shallow, opt-in checks; nothing stops a bad result from shipping | Every render is checked and scored, with a close-up of each problem and a suggested fix; real defects block export. Optional certified mode locks each stage until its checks pass |
| **Setup** | None | Install the editor and a local server on your PC | **None, hosted in the cloud** |

### Why editor-based tools leave the AI half-blind

Traditional pixel-art editors are brilliant tools, but they were built for **a human sitting in front of a screen**. A human looks at the canvas constantly, notices a wonky pixel instantly, and judges the result by eye. When an AI is plugged into such an editor, it gets a remote control for a tool whose whole workflow assumed eyes and hands it doesn't have. It can issue commands, but nothing in the editor makes it:

* decide the light direction, ground contact points or palette *before* drawing,
* look at the result at real size,
* notice that frame 3 of a walk cycle drifted by 2 pixels,
* stop and undo when an edit made things worse.

The AI has to improvise a whole discipline of quality control on its own, every single time.

### How PixelCore puts the AI in charge

PixelCore turns that discipline into the **tools themselves**, so the agent doesn't have to reinvent it each session. The agent is not handed a canvas and left alone; it is handed a studio with a workflow, and it runs that workflow end to end:

1. **The AI plans.** It decides what it is drawing, where the light comes from, which way the wind blows and what must stay on the ground *before* drawing. It can write this down as a plan, so the decisions can't silently drift later.
2. **The AI draws by hand, as data.** It draws the shapes itself with pixel-art drawing tools (polygons, curves, single pixels, dithered gradients), big shapes first and details last. Ready-made figures exist only as rough stand-ins for sizing and posing. The scene is a spec (layers, steps, frames), not a pile of mouse-like clicks. The agent can read it back, reason about it and re-render it exactly. A scene is something it can *understand*, not just something it has *produced*.
3. **The AI looks.** Every render comes back as a picture, with enlarged close-ups of the areas that need attention. It can also inspect its work at native 1×, zoomed in, in a simple light/dark value view, with onion-skin and flicker-diff boards. Each review is tied to a specific revision, so it can't wave through an old picture and claim it checked the new one.
4. **The AI judges.** The studio scores the result and explains each problem with a concrete fix, and the AI decides what to change. For planned moments of an animation it can record what it saw, in which frame, and whether it passes; a "pass" has to be backed by the actual render.
5. **The AI fixes only what's broken.** Surgical patches target a region or layer, keep 100% of the pixels outside it, and snap new pixels to the locked palette.
6. **The AI backs out of mistakes.** Every revision is snapshotted. If a change scores worse than the best one so far, the studio flags the regression and the agent can roll back in a single call.
7. **The AI ships.** Export to GIF, APNG, sprite sheet or editor-compatible JSON, with a short quality summary for you. Real defects (an empty canvas, see-through holes, a loop that jumps) must be fixed first; everything else is advice the AI weighs, so it never has to damage the art to get past a check.

**Optional certified mode.** When you want the strictest process, ask for certified mode: every stage stays locked until its checks pass (written plan, approved first frame, reviewed animation, all quality checks), and the exported file is marked certified.

The human's role becomes what it should be: describe what you want, and review the result.

---

## Why pixel art is so hard for AI (unlike regular 2D art)

In a normal 2D picture, 10 slightly off pixels barely matter. In a small sprite or animation, **2 misplaced pixels can ruin a face, make a foot float in the air, or break the whole look.**

With typical AI tools the agent can't really fix small mistakes:

* **Black-box generators** spit out one baked image: no layers, messy colors, uneven pixel sizes. If frame 3 of a walk cycle shifts by 2 pixels, the AI can't just fix those 2 pixels. It has to roll the dice again.
* **Local editor tools** make you install and configure extra software on your own computer before you can start, and they offer no pixel-art rules or self-checks for the AI.
* **Basic drawing tools** give the AI a canvas without pixel-art discipline, so colors pile up, edges get messy and loops don't line up.

---

> PixelCore doesn't replace a desktop editor for a human artist. It exists so that an **AI agent** can do the whole job itself, and do it well.

---

**Use it here:**
For website: https://apify.com/indielord/pixel-art-studio-mcp
To connect: https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp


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
