# Digest: week of 21 December 2026

## Worth your time

### 1. How two basketball coaches built an AI assistant coach with Claude Code | Bill Dettering and Mike Murphy (Hoopsalytics)
Source: Lenny's Newsletter | Date: 7 December 2026
Link: https://www.lennysnewsletter.com/p/how-two-basketball-coaches-built

Bill Dettering and Mike Murphy, high school basketball coaches, used Claude Code to add an AI assistant coach to their existing PHP and MySQL platform, Hoopsalytics. They encoded their own coaching judgment into prompts, turning raw box scores and game data into scouting reports, lineup recommendations and shooting evaluations phrased in language their players already understand. A scouting process that used to take six hours of video review now takes minutes, and they test and swap models using OpenRouter rather than committing to one provider.

Why this is useful to you: It is a concrete template for turning your own judgment into a Claude Code skill, in India Grace or your own practice, rather than hoping a generic prompt gets the nuance right.

### 2. Your company won't let you get good at AI, so practice at home. Paste the companion guide's first prompt, complain about your week and get a useful result in 15 minutes.
Source: Nate B Jones | Date: 15 December 2026
Link: https://natesnewsletter.substack.com/p/ai-at-work-falling-behind

Nate Jones argues that waiting for your employer to sanction AI experimentation leaves you permanently behind people who practice on their own time, and he walks through a specific exercise: paste a frustration from your week into AI, let it ask clarifying questions, and build something useful from it in about 15 minutes. He frames the real skill gap as not knowing a particular tool but being able to improve your own use of AI faster than the field moves.

Why this is useful to you: It is a direct, low stakes way to build your Claude Code fluency outside work, using your own weekly frustrations as the raw material rather than a textbook exercise.

### 3. Executive Briefing: MongoDB's Pete Johnson asks leaders which AI model will be best for their agents in 18 months. Why your company's memory could matter more.
Source: Nate B Jones | Date: 20 December 2026
Link: https://natesnewsletter.substack.com/p/enterprise-ai-agent-memory

Nate Jones argues that as models converge in capability, the real differentiator for a company's agents becomes its memory system, the layer that stores what has already been learned so it survives a model swap. He covers a real case of two and a half years of code review comments being turned into an automated reviewer, a study of support staff showing where institutional memory has the most economic value, and a suggested January exercise to find the corrections your own workflow keeps repeating.

Why this is useful to you: It gives you a concrete way to think about memory for any agent or skill you build in Claude Code, so your setup keeps its value even as you move between models.

### 4. You could tell an engineer what's wrong with software you'd never know how to build. How you'd start building it yourself, from phone videos to the first two prompts.
Source: Nate B Jones | Date: 18 December 2026
Link: https://natesnewsletter.substack.com/p/gpt-6-3-astra-review

Nate Jones reviews GPT-6.3 Astra and its new Persistent mode, which lets a coding agent work for hours or overnight on a task, and walks through a worked example of a non coder building working practice software from a dance teacher's phone videos, including the first two prompts used. He also covers how to find recurring customer or user problems and bring fixes to a team the next working day.

Why this is useful to you: The worked, non coder build example is a useful pattern for how you could use Claude Code or a similar agent to build small tools for India Grace or your own admin without writing code yourself.

### 5. 🎙️ How I AI: GPT-6.3 Astra review + How Metaview hit 90% AI adoption company-wide
Source: Lenny's Newsletter | Date: 14 December 2026
Link: https://www.lennysnewsletter.com/p/how-i-ai-gpt-63-astra-review-how

In this podcast episode, product leader Claire Vo puts GPT-6.3 Astra and Codex's new Persistent mode through 72 hours of real work spanning code cleanup, QA, accounting, stock research and animated video, finding Astra excellent at execution but weaker at product judgment over long autonomous runs. She also covers how Metaview reached 90 percent AI adoption company wide.

Why this is useful to you: The accounting and stock research use cases, and the point about trusting a model to execute but not to decide what to build, map directly onto how you might use AI for India Grace's finance and stock work.

### 6. Should You Turn Off Meta’s Automatic Events?
Source: Jon Loomer (Meta ads) | Date: 15 December 2026
Link: https://www.jonloomer.com/should-you-turn-off-meta-automatic-events/

Jon Loomer tests Meta's AI driven Automatic Events feature, which scans a website and proposes standard conversion events to add automatically, and finds it recommending several events he already fires manually under different conditions, which would have created duplicate, inflated conversion counts if accepted without checking. He recommends reviewing each suggested event against your existing setup before approving it, since Meta's Events Manager does not show which page triggers each one.

Why this is useful to you: This is directly applicable to India Grace's Meta ads account, since accepting these recommendations unchecked could silently distort your conversion reporting and the campaign optimisation based on it.

### 7. Value Rules for Placements Update When Lowering Bids
Source: Jon Loomer (Meta ads) | Date: 14 December 2026
Link: https://www.jonloomer.com/qvt/value-rules-placements-lowering-bids/

Meta has cut the maximum bid reduction advertisers can apply to a placement through value rules from 90 percent to 50 percent, effectively ending the ability to fully exclude a weak placement like Audience Network from Sales, Leads, Engagement and App Promotion campaigns. Jon Loomer judges the practical impact as limited for most Sales and Leads campaigns, but notes it matters more for Engagement campaigns optimising for video views.

Why this is useful to you: If India Grace's Meta campaigns use value rules to steer spend away from weak placements, this caps how far you can push that lever, and it is worth checking in your own account.

### 8. Lies, Damned Lies, and AI Benchmarks
Source: Hamel Husain | Date: 17 December 2026
Link: https://hamel.dev/blog/posts/benchmarks/

Hamel Husain surveys recent audits of popular public AI benchmarks and finds widespread problems, including impossible tasks, grading errors, and scores that swing by 20 points or more just from rerunning the same model and judge, which undermines the model leaderboards that get cited when choosing which AI to use. He argues these flaws mean benchmark scores should not substitute for testing a model on your own real tasks.

Why this is useful to you: It is a useful caution for how you choose between Claude, GPT and other models for your own work and for India Grace, favouring your own quick tests over trusting a leaderboard ranking.

## Major news

- OpenAI released GPT-6.3 Astra on 11 December, a well received upgrade with a new Persistent mode that lets its coding agent work for hours unsupervised: https://thezvi.substack.com/p/almost-everybody-likes-astra-63
- Anthropic says it will block its next Opus model from doing research on LLM pretraining, deliberately slowing its own pace of AI research for safety reasons: https://www.anthropic.com/news/expanding-safeguards-ai-research
- Anthropic's internal "Model 7" has raised its own risk assessment for misalignment and automated AI research from low to uncertain, one of its most significant safety disclosures yet: https://thezvi.substack.com/p/risk-rises-for-anthropics-model-7
- Attorneys general from four US states sued OpenAI, Anthropic, Google, Meta and others, seeking a court order to halt training of new models until safety can be proven: https://thezvi.substack.com/p/state-attorneys-general-sue-to-halt

## Ideas to try

1. Check India Grace's Meta Events Manager for the "Add missing events" alert Jon Loomer describes. Review each recommended event against what you already fire manually before accepting it, so you do not create duplicate conversion events that inflate reported performance.
2. Following the Hoopsalytics example, write a Claude Code skill that encodes your own judgment on one recurring India Grace decision, such as when to reorder stock or what counts as a healthy cash position, using the language you already use, the way Bill and Mike encoded their coaching vocabulary into prompts.
3. Use the approach in Nate Jones' practice at home piece: pick one personal admin task you repeat weekly, paste a rough complaint about it into Claude, and build a small working prompt or skill for it in 15 minutes, rather than waiting for work to hand you a sanctioned project to practice on.

## Sources that failed

- swyx, Latent Space: could not connect (host not reachable from this environment)
- Claude Code releases: fetch failed with HTTP 403
