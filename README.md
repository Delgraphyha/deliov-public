# DELIOV – Creator Studio

**Content planning, social media insights and creative workflows for creators and small teams.**

[Visit DELIOV](https://creator.delgraphyha.com) · [Privacy](https://creator.delgraphyha.com/privacy) · [Contact support](mailto:support@delgraphyha.com)

[![mcptry](https://mcptry.com/badge/io.github.Delgraphyha/deliov)](https://mcptry.com/servers/io.github.Delgraphyha/deliov)

DELIOV is an independent creator software project developed in Hamburg, Germany, available in English, German and Persian. It combines everyday content planning and selected social-media insights in one workspace.

## What you can do

- Plan content and manage calendar drafts.
- Review titles and explore keyword patterns using manually supplied examples.
- Organize media and research publicly available competitor information within supported workflows.
- View official YouTube channel statistics inside the signed-in owner's DELIOV dashboard.
- Connect eligible Instagram professional accounts and Facebook Pages for supported read-only insights.
- Use the DELIOV MCP connection for supported status and planning tools.

Automatic social-media publishing is not yet enabled. TikTok integration and additional advanced optimization features are under development. The platform does not claim verified keyword search volumes, guaranteed rankings or predicted views.

## Get started

Visit [creator.delgraphyha.com](https://creator.delgraphyha.com). Paid subscriptions are available for customers in Germany: Starter €12/month and Pro €29/month. See the website for current availability and plan details. Feedback from creators, developers and small social-media teams is welcome.

## Deutsch

DELIOV ist ein in Hamburg entwickeltes Creator Studio für Content-Planung, Titelanalyse, Medienorganisation und ausgewählte Social-Media-Statistiken. YouTube-Kanalstatistiken bleiben im geschützten Dashboard; Instagram und Facebook unterstützen ausgewählte lesende Funktionen. Die Oberfläche ist auf Deutsch, Englisch und Persisch verfügbar. Automatische Veröffentlichungen sind derzeit nicht freigeschaltet. [DELIOV entdecken](https://creator.delgraphyha.com).

## فارسی

DELIOV یک محیط مدیریت محتوا برای تولیدکنندگان و تیم‌های کوچک است که در هامبورگ توسعه می‌یابد. برنامه‌ریزی محتوا، بررسی عنوان، مدیریت رسانه و آمار مجاز شبکه‌های اجتماعی را یکجا ارائه می‌کند. آمار یوتیوب فقط در داشبورد محافظت‌شده دیده می‌شود. انتشار خودکار هنوز فعال نیست. [ورود به DELIOV](https://creator.delgraphyha.com).

## For developers: MCP connection

- Remote endpoint: `https://creator.delgraphyha.com/mcp` (Streamable HTTP, OAuth 2.1 + PKCE, dynamic client registration; discovery at `/.well-known/oauth-protected-resource/mcp` and `/.well-known/oauth-authorization-server`).
- Supported tools include system status, workspaces (names and roles), active features, network connection state, recent error codes, title/tag insights from caller-supplied data, and calendar draft workflows.
- YouTube channel data and derived metrics are not exposed through MCP. No publishing or social actions are available through this connector.
- Account access and appropriate authorization are required for restricted tools.

This public repository contains **documentation only**. DELIOV is proprietary software; its private source code, credentials and customer records are not published here.

## European AI Initiative — DELIOV & TOZI

DELIOV is being developed as an AI-assisted creator and growth platform: social-media insights, content planning and creative workflows. Features and integrations are at different stages of validation. The scope of the public MCP interface is limited to the documentation above.

TOZI is a separate, long-term AI research and development project: a modular assistant with independent knowledge, controlled memory, interchangeable models and a roadmap toward controlled coding and debugging tools. It is not a fully independent foundation model today. The long-term ambition is to operate computing infrastructure under our own control in Germany, supplemented by solar energy; this infrastructure has not yet been built.

We welcome product feedback, sharing, technical collaboration and expressions of interest in future voluntary financial support. No payments are currently being accepted through this initiative, which is separate from DELIOV subscriptions, and no equity, returns or repayment are promised. Official updates are available at [Delgraphyha — European AI Initiative](https://delgraphyha.com/#initiative).
