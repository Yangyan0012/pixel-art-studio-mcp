# Privacy Policy

**IndieLord Pixel Art Studio MCP**

Effective date: 2 December 2026

This Privacy Policy describes how IndieLord (“IndieLord,” “we,” “us,” or “our”), collects, uses, stores, and shares information when you use the IndieLord Pixel Art Studio MCP server (the “Service”), including when you connect to it from Claude or another Model Context Protocol (MCP) client.

The Service is a **hosted, deterministic pixel-art canvas and rendering engine**: a programmable drawing studio that Claude or other AI agents operate through MCP tools (plan, draw, inspect, patch, and export). **The Service does not run any AI image-generation, text-to-image, diffusion, or other generative media model, and it does not invent pixels from a prompt.** An MCP client issues structured drawing and review commands; the Service renders those commands from a scene specification, the same way a drawing editor would.

If you have questions about this policy, contact us at **unleolssloe@gmail.com**.

This policy is meant to be hosted at a public HTTPS URL (for example on this showcase repository or a website) and submitted with a Claude Connectors Directory listing.

---

## 1. Who this policy covers

This policy applies to:

- People who connect the Service to Claude or another MCP client
- People who create or use artwork, scene specifications, or exports through the Service
- People who contact us for support

The Service runs on the [Apify](https://apify.com) platform. If you create an Apify account, sign in with Apify OAuth, or use an Apify API token, Apify also processes information as described in the [Apify Privacy Policy](https://docs.apify.com/legal/privacy-policy) and related terms. This policy explains what IndieLord does with information in connection with Pixel Art Studio. It does not replace Apify’s own policy for your Apify account, billing, or platform use.

---

## 2. Information we process

We process only what is needed to run the studio, authenticate you, render and export artwork, and provide support.

### 2.1 Information you or your MCP client send

- **Scene specifications and drawing commands**, such as layers, drawing steps, frames, palettes, motion or lighting plans, and patch or export requests
- **Session identifiers** created when a studio session begins
- **Optional reference material** you or the client attach for study (for example an image you provide through the reference tools)
- **Support messages**, including your email address and any information you include when you contact us

We do **not** ask the MCP client for your Claude conversation history, Claude memory, conversation summaries, or unrelated files on your device. We only receive the tool arguments and files the client actually sends to the Service.

### 2.2 Account and authentication information

Running studio tools requires an Apify account.

- **Apify OAuth (recommended).** You sign in to Apify in the browser and approve access. We do not receive your Apify password. Apify issues access credentials to the MCP connection according to Apify’s authentication flow.
- **Apify API token (fallback).** Some clients send an `Authorization: Bearer` token that you create in Apify Console. That token is a secret. We use it only to authenticate requests to the Service on the Apify platform. We do not ask you to paste tokens into public listings, emails, or this repository.

We may see identifiers that Apify associates with the authenticated account (for example an account or run identifier) so we can execute and bill the requested tools.

### 2.3 Artwork and run data

To render, inspect, and export artwork, the Service may process and temporarily store:

- In-memory **session state** (the current scene, revisions, quality-check results, and inspection views) while a session or Actor run is active
- **Rendered frames and export files** (for example PNG, GIF, APNG, sprite sheets, or editor-compatible JSON) and download links
- **Actor run records** on Apify, which can include inputs, logs, and default storage used for that run (such as a key-value store that may hold input, output, or exported files)

### 2.4 Technical and usage data

The hosting platform may record technical information needed to operate, secure, and bill the Service, such as request timestamps, tool names invoked, success or error status, resource usage, and IP or connection metadata. Pricing is pay-per-event on Apify; usage events are processed for billing and reliability.

### 2.5 Information we do not intentionally collect

We do not require your government ID, payment card details (Apify handles platform payments), precise geolocation, or health information. Please do not send sensitive personal data, secrets, or other people’s personal data in scene specifications, reference images, or support emails.

---

## 3. How we use information

We use the information above to:

- Authenticate you and run the tools you request
- Keep session state so you can plan, draw, inspect, patch, roll back, and export
- Generate downloadable artwork and quality summaries
- Operate, secure, debug, and improve the reliability of the Service
- Calculate usage and billing on the Apify platform
- Respond to support requests and meet legal obligations

**The Service does not call or host an AI image-generation or diffusion model.** Rendering is a deterministic function of the scene specification and drawing commands the client sends. **We do not use your scene specifications, artwork, reference material, or account information to train machine-learning or generative AI models, and we do not send that material to a third-party image generator.**

---

## 4. How we store information and how long we keep it

- **In-memory session state** is kept only while the relevant session or Actor run is active. It is not intended as a long-term archive.
- **Apify Actor runs and default (unnamed) storages.** The Service is hosted on Apify. Run records and unnamed default storages (including default key-value stores that may hold inputs, outputs, or exports) are retained according to Apify’s storage and account rules. Unnamed key-value stores typically expire after **7 days**, unless you rename them or your Apify plan specifies a different retention period. Named storages may be retained until you delete them.
- **Export download links** point at files stored for the related run or storage record and become unavailable when that storage expires or is deleted.
- **Support emails** are kept only as long as needed to handle your request and any related follow-up.

You can review and delete many run and storage records yourself in [Apify Console](https://console.apify.com/). You may also ask us to help with deletion at **unleolssloe@gmail.com**.

---

## 5. How we share information

We do not sell your personal information.

We share information only as follows:

- **Apify Technologies s.r.o.**, which hosts the Actor, provides OAuth and API-token authentication, stores run and storage data, and processes billing. Apify acts as our hosting and infrastructure provider. See the [Apify Privacy Policy](https://docs.apify.com/legal/privacy-policy).
- **Your MCP client** (for example Anthropic’s Claude) receives tool results that the Service returns, such as rendered previews, scores, and export links, because you asked that client to call the Service.
- **Service providers** who help us operate email or support, if we use them, and only as needed to provide that help.
- **Legal and safety disclosures** if we are required to do so by law, or to protect the rights, safety, or security of IndieLord, our users, or others.

We do not list your artwork in a public gallery unless you choose to share a link yourself.

---

## 6. Security

We host the Service on Apify and rely on Apify’s platform controls, HTTPS for the remote MCP endpoint, and authentication (OAuth or a Bearer token) before studio tools run. No method of transmission or storage is completely secure. You can reduce risk by using OAuth instead of embedding a token in a config file, by treating API tokens like passwords, and by not placing secrets in scene specifications or this repository.

---

## 7. Your rights and choices

Depending on where you live, you may have rights to access, correct, delete, or obtain a copy of personal information we hold about you, to object to or restrict certain processing, and to withdraw consent where processing is based on consent.

To exercise these rights, email **unleolssloe@gmail.com**. You can also:

- Disconnect the connector in your MCP client
- Revoke Apify OAuth access or rotate an Apify API token in Apify Console
- Delete Actor runs and storage records in Apify Console

We may need to confirm your request is authorized. If your request concerns data Apify holds as part of your Apify account, we may direct you to Apify’s own privacy channels as well.

---

## 8. Children

The Service is not directed to children under 16, and we do not knowingly collect personal information from children under 16. If you believe a child has provided us with personal information, contact **unleolssloe@gmail.com** and we will take steps to delete it.

---

## 9. International processing

The Service is provided through Apify’s cloud platform. Information may be processed in the countries where we, Apify, or their subprocessors operate. If you access the Service from another country, your information may be transferred to those locations.

---

## 10. Changes to this policy

We may update this Privacy Policy from time to time. We will post the updated policy at this URL and change the effective date above. If a change is material, we will provide a more prominent notice when appropriate. The updated policy applies to information we process after it becomes effective.

---

## 11. Contact

For privacy questions, requests, or complaints about IndieLord Pixel Art Studio MCP:

**Email:** unleolssloe@gmail.com

**Product / documentation:** [https://apify.com/indielord/pixel-art-studio-mcp](https://apify.com/indielord/pixel-art-studio-mcp)

**MCP endpoint:** [https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp](https://mcp.apify.com/?actors=indielord/pixel-art-studio-mcp)

For questions about your Apify account, platform billing, or Apify’s own data practices, contact Apify at [privacy@apify.com](mailto:privacy@apify.com) or see the [Apify Privacy Policy](https://docs.apify.com/legal/privacy-policy).
