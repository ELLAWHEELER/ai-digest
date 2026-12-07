# Digest: week of 7 December 2026

## Worth your time

### Turning Two Stream Decks Into a Live Control Panel for the House
Source: Daniel Miessler
Date: 2026-11-28
Link: https://danielmiessler.com/blog/stream-deck-home-control?utm_source=rss&utm_medium=feed&utm_campaign=website

Daniel Miessler's own AI assistant, Kai, wrote this post describing how it built a live home control panel across two Stream Decks, wiring thermostats and lights through the Matter smart home protocol so the plugin can read and write devices directly on the local network rather than relying on a cloud service or a fragile screen automation. The post includes the open source code and the prompts you can hand your own agent to build something similar for your own home.
Why this is useful to you: it's a concrete, documented example of an agent being used to automate a real piece of daily life end to end, including the troubleshooting along the way, which is exactly the kind of personal admin project you're learning to build with Claude Code.

### Don’t Assume Intent From a Meta Ads Action
Source: Jon Loomer (Meta ads)
Date: 2026-12-01
Link: https://www.jonloomer.com/assume-intent-meta-ads/

Jon Loomer explains that a Meta ad result, such as a click, a video view or a form completion, doesn't necessarily mean someone was genuinely interested, because Meta's delivery algorithm is "literal": it simply shows your ad to whoever is statistically most likely to take the specific action you optimized for. He illustrates this with his own 2012 mistake of buying cheap page likes that turned out to come from serial likers with no real interest in his content.
Why this is useful to you: this is a core principle worth applying to India Grace's Meta ads results, a good looking click or engagement number doesn't automatically mean a real customer was interested, so it's worth checking what happens after the click before trusting the number.

### Click Attribution Reporting Update Effective November 5th
Source: Jon Loomer (Meta ads)
Date: 2026-11-30
Link: https://www.jonloomer.com/qvt/click-attribution-reporting-update/

Meta has changed how click based conversions are reported as of November 5, so that only conversions after an actual link click count under click attribution, while conversions that follow other actions like comments or shares move into a separate "engage through" bucket. Loomer notes the change mainly affects conversions happening two to seven days after a non-link social interaction, which will simply stop being counted at all, and advises watching for an unexplained drop in reported results around that date.
Why this is useful to you: if India Grace's Meta ads reporting shows an unexplained dip in conversions around early November, this reporting change rather than an actual drop in sales could be the cause, so it's worth checking before troubleshooting the ads themselves.

### An app that would normally show up four months after a strategy meeting got built during the meeting itself. What that changes about your job as a manager.
Source: Nate B Jones
Date: 2026-12-02
Link: https://natesnewsletter.substack.com/p/chatgptforce-salesforce-ai-agents

Nate Jones talks to Salesforce's Patrick Stokes about ChatGPTforce, a product that lets people do their Salesforce work directly inside ChatGPT rather than logging into Salesforce at all, and describes watching Salesforce's own CRO build a working app mid meeting instead of waiting months for one. The piece argues this shifts what matters in a software product away from who built the interface and toward who holds the judgment, access and governance behind an agent that can actually act on company data.
Why this is useful to you: it's a useful real world example of how fast an agent can now turn a plan into a working tool, and a reminder that when you build your own automations for India Grace or your personal admin, the harder and more important part is the judgment and guardrails behind the action, not the interface.

### Lenny's Podcast: Coding is solved—now what do we do?
Source: Simon Willison
Date: 2026-11-29
Link: https://simonwillison.net/2026/Nov/29/lennys-podcast/

In his second appearance on Lenny Rachitsky's podcast, Simon Willison discusses how the job of a software engineer has shifted now that typing out code is no longer the scarce skill, while deciding what's worth building, weighing tradeoffs, and checking that something is secure and performant remain squarely human responsibilities. He also explains why he isn't especially worried about AI takeover scenarios, arguing that human agency, not AI agency, is what will shape how things actually play out.
Why this is useful to you: this is directly relevant to how you're learning Claude Code, it's a reminder that the valuable skill to build is judgment about what to make and how to check it, not typing speed, which is exactly where to focus your own practice.

### The Organizational AI Gap
Source: Ethan Mollick, One Useful Thing
Date: 2026-11-30
Link: https://www.oneusefulthing.org/p/the-organizational-ai-gap

Ethan Mollick describes a pattern he's hearing from executives everywhere: small teams of two or three people are becoming ten to a hundred times more productive with AI, but this creates organizational strain rather than a company-wide boost, because AI today is still a "single-player" technology that doesn't automatically make a whole organization more than the sum of its parts. He and Lilach Mollick propose a framework of four ways an organization can go "multiplayer" with AI, ranging from AI as a teammate to AI as shared infrastructure everyone works through.
Why this is useful to you: as you help run India Grace while building your own AI skills, this gives you useful language for thinking about how AI driven productivity gains in one part of a small business, such as your own automations, can either strain the rest of the team or lift it, depending on how it's shared.

### My AI video stack: 5 workflows with Gemini 4 Neon and Claude Opus 5.5
Source: Lenny's Newsletter
Date: 2026-11-30
Link: https://www.lennysnewsletter.com/p/my-ai-video-stack-5-workflows-with

Claire Vo walks through five AI video workflows she actually uses, including turning a long recording into a short clip with Gemini 4 Neon, making a product video from a changelog with Claude Opus 5.5 and Suno, and turning blog posts into a fully animated weekly podcast with ElevenLabs voice clones. She also shares the habit that turns a one off experiment into a workflow she reuses every week.
Why this is useful to you: these are concrete, repeatable workflows rather than demos, and several could adapt directly to India Grace content, such as turning product shots or a blog update into a short video or audio piece using tools you already have access to through Claude.

### From Specifying Actions to Specifying What We Want
Source: Daniel Miessler
Date: 2026-12-07
Link: https://danielmiessler.com/blog/specifying-what-we-want?utm_source=rss&utm_medium=feed&utm_campaign=website

Daniel Miessler argues that the biggest shift coming to AI and agent engineering is a move away from telling an AI exactly what actions to take, and toward specifying what outcome you actually want, since AI is quickly surpassing people at execution but still can't read your mind about the goal. He expects both the underlying models and the harnesses built around them to get much better at helping you define and refine that goal before execution even starts.
Why this is useful to you: it's a useful way to think about the skills and automations you build in Claude Code, the more clearly you can specify the outcome you want rather than the steps to get there, the more of the work you'll be able to hand off.

## Major news

- The US government and major technology and AI companies, including Anthropic and OpenAI, issued a joint statement, and the NSA issued an advisory, urging a rapid industry wide migration to post-quantum cryptography, after non-public research at both labs found unexpected weaknesses in some of the cryptography that protects the internet: https://www.anthropic.com/news/joint-statement-post-quantum-cryptography

## Ideas to try

- Before trusting a conversion number in India Grace's Meta ads reporting this month, check it against the November 5th click attribution change described by Jon Loomer, an unexplained drop may be a reporting artifact rather than a real change in sales.
- Pick one small recurring admin task of your own, such as a weekly stock check or supplier email, and try specifying the outcome you want rather than the steps, following Daniel Miessler's idea, then see how much of the step by step work Claude Code can work out on its own.
- Try one of Claire Vo's five AI video workflows on a real India Grace piece this week, for example turning a recent product photo set or blog style update into a short video with Claude and a tool like Suno or ElevenLabs, and judge whether it's worth repeating.

## Sources that failed

- swyx, Latent Space: ProxyError (unable to connect to proxy while fetching the feed)
- Claude Code releases: HTTP 403
