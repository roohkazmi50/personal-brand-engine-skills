# Personal Brand Engine Skills

Six free Claude skills that turn your real work into a consistent personal brand. I built them to market my own GoHighLevel, CRM and automation work, and cleaned them up so any freelancer or specialist can use them.

| Skill | What it does | When |
| --- | --- | --- |
| [brand-win-to-content](brand-win-to-content/SKILL.md) | Logs a win in your wins log, writes LinkedIn, X, Instagram, Facebook and Threads posts, and drafts a case study and resume bullets when it fits. | Every time you finish something |
| [brand-monday-video-topics](brand-monday-video-topics/SKILL.md) | Researches YouTube, Reddit, LinkedIn and X for what your buyers ask this week and gives you 3-4 video topics with ready 60-second scripts. | Mondays |
| [brand-friday-consistency-audit](brand-friday-consistency-audit/SKILL.md) | Checks that LinkedIn, portfolio and resume match your wins log and lists what is missing or out of date. Read-only. | Fridays |
| [brand-carousel-builder](brand-carousel-builder/SKILL.md) | Plans a 5-10 slide carousel with a proven framework, writes the copy and captions, and designs it in Canva as a draft. | When a win deserves a carousel |
| [brand-linkedin-profile-refresh](brand-linkedin-profile-refresh/SKILL.md) | Rewrites your headline, About, Featured, Experience and Skills from your real results. | When your profile is behind |
| [brand-repurpose-content](brand-repurpose-content/SKILL.md) | Turns one video, Loom, case study or long post into a week of posts. | After any big piece of content |

## What I learned building it

- **Log first, post second.** One wins log (date, update, result, client type, used on, status) is the single source of truth. Every post, case study and resume line comes from it, so the numbers never drift.
- **Never invent a number.** Every skill marks missing facts as [ASK] instead of guessing.
- **Draft only.** No skill publishes, schedules or sends anything. I skipped auto-posting skills on purpose.
- **Client privacy by default.** No client names, data or screenshots unless the client says yes. "A US agency client" works fine.
- **Write for each platform.** A LinkedIn post, a tweet and an Instagram caption are different jobs: different length, hook and CTA.
- **Ban the AI tells.** No "it's not X, it's Y", no "The result?" reveals, no em dashes, no buzzwords.
- **Check consistency weekly.** The Friday audit catches a LinkedIn number that no longer matches the resume.

## How to install

1. Download this repo (Code > Download ZIP) or clone it.
2. Open each `SKILL.md` and fill in the placeholders: `YOUR_NAME`, `YOUR_NICHE`, `YOUR_BUYER`, `YOUR_PROOF_POINTS`, `YOUR_WINS_LOG` and any others under "Fill these in first". Use only real numbers.
3. In Claude, go to Settings > Capabilities > Skills and upload each skill folder (zip it if asked). In Claude Code, copy the folders into `~/.claude/skills/`.
4. Make a wins log: a Google Sheet with the columns Date, Update, Result, Client type, Used on, Status.
5. Send Claude a win ("Finished a GHL booking workflow for a US agency client, 40 calls booked in 2 weeks") and it runs brand-win-to-content.

## Sample result

My own proof points, used across every post these skills write: **1.71K+ opt-ins, 73 confirmed appointments and a 70%+ confirmation rate in one week**. Each skill keeps the timeframe attached so a one-week result is never shown as a career total.

## Credits

These skills are my own adaptations. They borrow ideas, rules and frameworks from these MIT-licensed projects. No code or files from them are copied here, so go to the source for the full versions:

- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills): platform rules, AI-tell blacklist and carousel frameworks.
- [blacktwist/social-media-skills](https://github.com/blacktwist/social-media-skills): length and hashtag specs per platform.
- [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills): trend, competitor and comment-mining method (swapped to plain web search here).
- [YonasValentin/personal-brand-ops](https://github.com/YonasValentin/personal-brand-ops): brand consistency principles.
- [TheCraigHewitt/skills](https://github.com/TheCraigHewitt/skills): carousel editorial pass and content repurposing.
- [jirawatp/resume-career-toolkit](https://github.com/jirawatp/resume-career-toolkit): LinkedIn headline and About formulas and result-first bullets.

## More from me

- [ghl-freelance-agent-skills](https://github.com/roohkazmi50/ghl-freelance-agent-skills): 3 Claude skills for GHL freelancers to find leads, write proposals and build Fiverr gigs.

## About me

I'm Syed Hussain Raza Kazmi (Rooh). I build GoHighLevel systems that turn leads into booked, confirmed appointments.

- Portfolio: [rooh.executions.io](https://rooh.executions.io)
- GitHub: [github.com/roohkazmi50](https://github.com/roohkazmi50)
- LinkedIn: [syed-hussain-raza-kazmi](https://www.linkedin.com/in/syed-hussain-raza-kazmi)

## License

MIT. See [LICENSE](LICENSE).
