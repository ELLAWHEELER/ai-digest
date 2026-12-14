# Digest: week of 14 December 2026

## Worth your time

### 1. How Metaview hit 90% AI adoption company-wide | Nick Mayhew
Source: Lenny's Newsletter, 9 December 2026
Link: https://www.lennysnewsletter.com/p/how-metaview-hit-90-ai-adoption-company

Metaview's ops and finance teams used Claude Code to turn a single spreadsheet that only one person understood into an analytics database wrapped in an MCP server, so anyone in the company can now ask plain language questions and get answers from live company data. The episode shows a live query breaking down AI adoption by team and tool, and explains how Metaview's head of finance went from spreadsheets to shipping pull requests, plus why they built their own internal coding agent rather than buying one.

Why this is useful to you: This is a close template for India Grace, turning scattered finance or stock spreadsheets into a database you or your sister can query in plain language with Claude Code and an MCP server, without needing to learn SQL.

### 2. I Hated GPT-6.2. GPT-6.3 Astra Changed My Mind.
Source: Lenny's Newsletter, 11 December 2026
Link: https://www.lennysnewsletter.com/p/i-hated-gpt-62-gpt-63-astra-changed

Claire Vo reviews OpenAI's new GPT-6.3 Astra model paired with Codex's new Persistent Mode, describing a 72 hour stretch where she removed almost 250,000 lines of code across three repos using a 70 subagent overnight run, plus everyday tasks like closing the books, researching stock and redesigning a front end. She is candid that Astra is a strong engineer but a poor project manager, and explains when she still switches to Claude or Gemini instead.

Why this is useful to you: It is a real worked example of letting an agent run long, unattended jobs and of switching between models for different tasks, both patterns worth testing on India Grace's own admin and finance work.

### 3. A Unified Theory of the Harness vs. Models Debate
Source: Daniel Miessler, 8 December 2026
Link: https://danielmiessler.com/blog/harness-vs-models-unified-theory?utm_source=rss&utm_medium=feed&utm_campaign=website

Miessler argues the harness versus models debate is a false choice: as models get smarter, the scripts and rules inside your Claude Code skills, hooks and workflows should stop telling the AI how to do a task and focus instead on what the ideal result looks like. He includes the exact prompt he uses to have his own AI assistant audit his harness and separate "how" instructions from "what" preferences.

Why this is useful to you: It is a concrete prompt and framework for reviewing your own Claude Code skills and memory setup, useful as you keep building out your personal automation practice.

### 4. Anthropic's 16-agent compiler stalled until a human redesigned the work. Why adding a 17th agent wouldn't have helped, and what did.
Source: Nate B Jones, 10 December 2026
Link: https://natesnewsletter.substack.com/p/when-to-use-multi-agent-ai

Jones pushes back on the idea that throwing more agents at a problem automatically helps, arguing that many AI swarm failures come from organisational disagreement rather than a lack of intelligence. He lays out four different multi-agent patterns that each fit different kinds of work, when to let a model organise its own team rather than hand build an agent hierarchy, and a simple test for whether a swarm's result will actually hold up.

Why this is useful to you: Useful groundwork before you design any multi-agent Claude Code workflow of your own, so you add agents where they genuinely help rather than where they just add noise.

### 5. Check Your Breakdowns: Meta May Be Using AI Text You Turned Off
Source: Jon Loomer (Meta ads), 8 December 2026
Link: https://www.jonloomer.com/meta-ai-generated-text-turned-off/

Loomer found that Meta was still inserting AI generated ad text and emojis into his ads even though he had switched off AI generated text options and set explicit Branding restrictions, including a Restricted Words list. He confirms the settings were genuinely off and walks through how he traced the problem using the breakdown by text report.

Why this is useful to you: Worth checking on India Grace's own ad account. Run a breakdown by text on recent campaigns to confirm Meta is actually honouring your branding and restricted word settings rather than silently overriding them.

### 6. Customer Lifecycle Strategy Updates
Source: Jon Loomer (Meta ads), 7 December 2026
Link: https://www.jonloomer.com/qvt/customer-lifecycle-strategy-updates/

Meta has updated its Customer Lifecycle Strategy setting, the control that lets you choose between acquiring new customers or getting conversions from your whole audience. You can now turn off the automatic customer exclusion that used to be forced on, and audience labels now have more influence over which audiences Meta suggests for exclusion, though its auto detected suggestions are still often outdated.

Why this is useful to you: If India Grace runs new customer acquisition campaigns, this change means you can regain control over which audiences get excluded rather than accepting Meta's forced defaults.

### 7. A web app for running live transcription through Cohere Transcribe 2
Source: Simon Willison, 7 December 2026
Link: https://simonwillison.net/2026/Dec/7/transcribe-2/

Willison used Claude Opus 5.5 to build a live transcription web app around Cohere's new open licence Transcribe 2 speech to text models, kicking the whole project off from his phone using Claude Code's Remote Control feature to run a session on his home computer. The resulting app detects pauses in speech to deliver results as you talk, rather than waiting for you to finish.

Why this is useful to you: A good demonstration of starting and steering a real Claude Code build entirely from your phone, directly relevant if you want to manage personal admin or small projects on the go.

### 8. Dictation on a Foot Pedal, a Hotkey, and a Mouse Button
Source: Daniel Miessler, 7 December 2026
Link: https://danielmiessler.com/blog/dictation-pedal-key-mouse?utm_source=rss&utm_medium=feed&utm_campaign=website

Miessler's AI assistant describes the small automation it built so he can start dictating to it from a foot pedal, a keyboard shortcut or a mouse button, with careful logic so a quick tap keeps dictation running while a longer hold stops it and only presses enter once the transcription has actually finished. It is a good example of iterating a small personal automation over several months rather than getting it right first time.

Why this is useful to you: A useful pattern for your own personal admin agents: small, reliable automations built around existing apps, refined gradually, rather than one big complex build.

## Major news

- Anthropic has raised its risk assessment for its newest internal model, Model 7, now rating the risk from automated AI research and development as "uncertain" rather than "low". https://www.anthropic.com/news/risk-report-updates
- Anthropic and OpenAI issued a joint statement on cryptographic weaknesses found while testing unreleased models, urging a faster move to post-quantum standards. https://www.anthropic.com/news/joint-statement-cryptography
- OpenAI released GPT-6.3 Astra, already drawing attention for surprisingly strong video and 3D generation capability. https://simonwillison.net/2026/Dec/13/astra-is-a-beast/

## Ideas to try

1. Audit India Grace's Meta ad account with a breakdown by text report, and confirm your Branding, Text Tone and Restricted Words settings are actually being honoured rather than silently overridden, following the method in the Jon Loomer piece above.
2. Try building a small MCP wrapped database for one piece of India Grace data you currently track in a spreadsheet, such as stock or cash flow, so you or your sister can query it in plain language with Claude Code, following the pattern Metaview used.
3. Run Daniel Miessler's harness audit prompt against your own Claude Code skills and memory files, separating out instructions that tell Claude "how" to do something from notes on "what" you actually want, and trim the ones a smarter model no longer needs.

## Sources that failed

- swyx, Latent Space: could not connect to the feed (network access to latent.space was blocked)
- Claude Code releases: the releases feed returned an HTTP 403 error
