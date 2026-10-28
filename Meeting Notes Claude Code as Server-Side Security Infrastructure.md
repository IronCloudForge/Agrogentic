# Meeting Notes: Claude Code as Server-Side Security Infrastructure

Oct 28, 2026 · @Paul Zedeck

## Session details

Lennart Lopin, CTO of Byte Federal, gave this final-day ISC2 Security Congress 2026 talk on using Claude Code as server-side security tooling, drawing on about two years of hands-on use.

| Item | Detail |
| --- | --- |
| Talk | Claude Code as Server-Side Security Infrastructure: From Proactive Hardening to Post-Breach Forensics |
| Speaker | Lennart Lopin, CISSP, CCSP, CSSLP. Chief Technology Officer (and CISO) of Byte Federal, which runs one of the largest Bitcoin ATM networks in North America. Grew up in Vienna after his family left East Germany in 1984, and holds a Master's in Computational Linguistics from German universities. His AI thesis led to "Prelude", a championship-winning chatbot in 2005. Early Bitcoin adopter. By his own account, about 20 years in the US and a FinTech startup co-founded about 10 years ago |
| Venue | ISC2 Security Congress 2026, final-day morning session |
| Speaker's environment | Byte Federal, a Bitcoin ATM operator in regulated financial services: third-party auditors, ISO 27001 certified, GLBA requirements (the transcript garbled his other designations) |
| Format | Slides, live audience polls, three Claude-narrated videos (Follow the Evidence 2:48, Look Before You Touch 3:05, Nobody Signed Off 3:11), Q&A and brainstorm planned for the end |
| Source | Automated transcript, which stops mid-sentence during the third video, plus the full slide deck |

The transcript ends partway through the red-team walkthrough, so the outcome of that demo, any closing remarks, and the Q&A are not covered. The deck supplies the remaining slides (Parts 3 and 4, takeaways, next steps) but not what he said about them, so that material is marked as coming from the slides. Tool and model names are as transcribed and may be misheard. The transcript rendered the speaker's name as "Leonard Lopez"; it is corrected here to match the session program.

## Executive summary

Lopin argues that attackers already operate at machine speed while defenders in regulated environments are held back by controls that made sense before agents existed, and that the answer is to bring agents into defense under tight, auditable boundaries rather than keep them out.

He walked through his own path: hardening personal servers with Claude Code, then diagnosing a friend's long-compromised WordPress host, then piloting the tool on a low-risk production server at his regulated employer. Auditors and the resulting AI policy stopped short of letting Claude live on servers. The compromise he reached was running Claude from administrator workstations, with its own server user, a time-limited SSH key, a pre-declared sudo allowlist, and full session logging.

He then described running agents continuously from cron to act as a small automated sysadmin, and finished with a red-team experiment pitting open Chinese models on a Kali box against two of his own Claude-defended machines. The transcript cuts off before that experiment's result.

The deck adds what the transcript does not reach: agents drafting compliance evidence with a human signing off, a table of where he still keeps a human in the loop, and a closing outlook he calls "p(bloom)", which argues that the immune system for AI is other AIs, with guardrails kept in infrastructure.

## Key takeaways

1. **The speed gap is the motivation.** His example: a webhook secret leaked in a GitHub repo, agents watching the repo got in within four minutes, and the company's 15-person security team needed 30 hours to work out what happened.
2. **Agents stay off the servers, but not out of them.** His company's policy keeps Claude off production hosts and runs it from administrator workstations over a short-lived, scoped, logged SSH connection.
3. **Allowlist arguments, not just commands.** Binaries such as `find` can run arbitrary commands (via `-exec`), so granting a command without constraining its arguments quietly restores full sudo.
4. **Audit AI with AI.** Claude's session logs are easy to parse, and a second model (Codex, Gemini and others) can review them as if a hostile actor had been on the box.
5. **Model behavior is a moving target.** Early models felt compelled to fix whatever they found. He says current models will hold a read-only system prompt and refuse a mid-session instruction to start changing files.
6. **Prompt and harness versus model is a balance.** He partly disagreed with a slide claiming prompts matter more than the model: a well-harnessed older or specialized model can compete, but frontier models look further around corners.
7. **An agent is a model, a harness, and a loop.** Cron plus a model API key plus a system prompt gave him a continuous mini-sysadmin that emails him when something looks off.

**His own closing takeaways (from the slides):** start with read-only forensics (highest value, lowest risk); connect, don't install; put guardrails in infrastructure first and the model second (you can audit sudoers, not intentions); close the escape hatches; and demand evidence, not conclusions (the model never approves itself).

## Detailed notes

### Opening poll and framing

The first poll asked whether the audience's organizations allow AI agent shell access to production systems. Roughly 10% appeared to answer "Yes, broadly", and Lopin said more people than he expected reported a complete prohibition or an unresolved question. Exact option labels and counts were not captured.

He said he co-wrote a book with Claude from a year of production use, No Human in the Loop: Cybersecurity in the Autonomous AI Age (2nd edition, 2026). He picked the title himself over Claude's wish to keep a human in it. The book is republished periodically through Amazon's self-publishing, and he said the field now moves faster than he can revise it. His slide promises to show every place he still keeps a human in the loop. His stated reason for writing it: attackers already work at machine speed, and regulated defenders are constrained for historical reasons (nobody wants an intern releasing a bank's customer data), which produces the imbalance behind large public breaches.

A slide sourced to that book claims a 450x speedup for autonomous network reconnaissance, 3 h 47 min against 3 to 5 days for a human team, and frames the shift as tools that wait for instructions versus agents that pursue goals and adapt. See my assessment below on that figure.

### Origin story

- He first used Claude Code at its release in February 2025, skeptical that a terminal agent beat a chat window.
- His benchmark was an abandoned open-source project stuck on Node.js 0.4. Chat-based AI had failed to modernize it.
- After repeatedly approving every step, he switched to the mode that skips permission prompts (early versions refused to run on an internet-connected machine, which was removed quickly). Watching it work through the upgrade unattended felt like a paradigm shift, and he walked for two hours afterward.
- The next question was whether it could work on servers. He found chained shell commands run at machine speed both impressive and addictive. His slide lists what he learned fast: it reads before it acts, explains its reasoning, chains tools he would never have combined, and does exactly what you allow (once reaching for rm -Rf). Lesson #1: the permission model is the security model, so the rest of the talk moves that boundary out of the agent and into infrastructure.

### Hardening and the WordPress forensics case

He first had Claude harden his own machines, aiming to raise a Lynis score and CIS-benchmark results. A friend then asked him to look at a WordPress site that had become slow, and Claude's session log became the first video. Findings, as narrated in the video:

The deck organizes proactive hardening into four checks: SSH and auth (root login, password auth, key hygiene, sudoers drift), exposure (listening services versus what should be listening, firewall versus reality), integrity (changed binaries, unexpected SUID files, world-writable paths), and hygiene (pending security patches, expiring TLS certs, stale accounts). Its output is a diff, not a change: the agent proposes and a human reviews and applies, a loop he keeps "for now." A read-only example session chained ss, debsums, find and journalctl through awk to inspect connections, package checksums, recently changed binaries and SSH logins.

- A process posing as a kernel thread was using 81% of CPU. Two disguised crypto miners were running.
- The upload folder held 376 PHP web shells, the oldest dating to July 2023 and the newest only hours old. A cron job relaunched a backdoor every five minutes, and a Perl IRC bot was listening for commands.
- Entry was through an upload handler that kept whatever file extension the attacker chose. It was changed to validate by content type across 10 upload points.
- Root was not compromised: SSH keys were all accounted for, with no new users and no planted setuid binaries. Load average fell from 8.6 to under 3 after cleanup.
- Seven weeks later the app stopped recognizing its users. Every response was exactly 409 bytes, the size of the nginx welcome page, because a web shell was disguised as Laravel's maintenance-mode file.
- Claude issued its own correction: its first sweep removed files ending in .php, but 113 more were hiding as images, audio and text. It moved to scanning for PHP content regardless of filename, and found nothing new after April.

The theme was "follow the evidence" and "I blocked a name, not the code." Lopin also joked about the tell-tale style of AI prose and the self-correcting tone Claude takes in these write-ups.

### Prompts versus models

The deck's slide is titled "The Prompts Matter But So Does The Model." In the transcript he partly disagreed with a prompts-matter-more framing, citing a point from Alyssa Knight's talk earlier in the conference: a frontier general model usually beats a more specialized one, but an older model with a better prompt, more knowledge and security post-training can approach frontier performance. He said some practitioners had been using Kimi K3 and GLM 5.3 to find bugs because frontier models now gate serious offensive-security work behind lengthy onboarding forms. His counterpoint is that each frontier release is more "awake" and looks further around corners, which a smaller tuned model with a good harness struggles to match.

The slide's four prompt patterns for forensic work:

1. **Scope.** Read-only; do not modify, restart, install or delete anything, and stop and ask if a step needs write access.
2. **Preserve first.** Capture volatile state (processes, connections, modules) to an evidence folder with SHA-256 hashes before analysis.
3. **Evidence, not conclusions.** For every claim, show the command and exact output line, and label each item FACT or HYPOTHESIS.
4. **Argue against yourself.** Assume an attacker made the box look clean, then ask what they would have done and where it would show.

### Moving into a regulated environment

1. **Pilot target.** A server with a small blast radius: hot backup, no PII, and an orchestration API that developers kept refining and tuning from its logs.
2. **Setup.** Claude ran as its own non-root user. When it hit permission walls, it was given a password that was reset every session, and later sudo rights for specific operations.
3. **Result.** Developers loved it. They could tell Claude to read a prepared prompt file, and it would chew through huge logs, profile code, and find which release slowed things down. The loop was deliberately not fully closed.
4. **Pushback.** Third-party auditors (ISO 27001, GLBA) raised the harder question of rolling this out to more exposed and important machines. He called the discussions painful.
5. **Outcome.** The company wrote an AI policy. It decided Claude would not be installed on servers, but could run from system administrators' workstations and connect remotely.

### Auditor questions and the decision

His slide for explaining this to an ISO 27001 company lists the questions auditors raise: where data goes and who the processor is; what the vendor's SLA promises on retention and training; what happens if customer PII lands in a prompt or log line; who is accountable for an agent's action and whether that can be proven; and how access is taken away instantly.

The resulting decision, "Connect, Don't Install," sets three trust boundaries for the same tool:

| Environment | Rule | Reason |
| --- | --- | --- |
| Corporate endpoints | No agent installs | Vendor SLA and data-handling terms did not meet the bar for PII-adjacent machines |
| Production servers | Remote, scoped, time-boxed | Agent runs from the operator's workstation; the server grants a temporary, revocable identity |
| His personal machines | Full autonomy | His risk and his data, the lab where the human-in-the-loop list shrinks first |

### The workstation-based access model

Under the revised setup, Claude still got its own user on each server, but with a time-limited SSH key that expires. Before connecting, it had to state which actions it wanted permission for, and those permissions were then installed on the server as scoped sudo. Everything it did was logged and could be turned into a report of its exact steps. Typical work was benchmark analysis, log parsing, spotting anything off, and optimization. Lopin's summary: the servers stayed AI-free even though AI improved them.

The deck summarizes the pipeline as temporary key, dedicated named user, scoped sudo allow-list via visudo, every command logged with sudo I/O replay, and revocation in minutes rather than tickets. Its example grant is a restricted authorized\_keys entry limited to one source address with an expiry time, plus a sudoers drop-in with log\_output and NOEXEC entries for three fixed commands (ss -tnp, debsums -c, last -Fi).

### Production incident video

The second video, from his corporate environment, covered a Docker container crash caused by an expired license. As narrated by Claude:

- It first checked its own notes for a prior renewal (July), then did not trust them and checked live expiry dates on every site, finding one expired.
- Two key files arrived. It read only their size and structure, behind a filter that masks long tokens before they reach the screen.
- It asked for access to one folder, wrote the revoke commands first, and when the grant silently failed, read the access list itself and found an empty mask blocking every named entry.
- It identified which copy was production (the crashed one, nothing listening on port 80), found the license was baked into the image, rebuilt through a guarded script (back up, verify each key appears exactly once, swap two lines, build, swap), and confirmed with a 200 from the real client in seven milliseconds.
- It reclaimed disk from 97% by pruning old images and build cache, caught a key it had missed on the web server, fixed an SSH lockout on a test server (PAM account locked), then handed back its access with the commands to remove it.
- The fix took five minutes. The motto: look before you touch.

### Continuous agents

In December 2025, a couple of months before OpenClaw appeared, he ran a model (he recalled Opus 4.6) in a loop on his own machines. The pattern: cron every 10 to 15 minutes calls a model through an OpenRouter key with a system prompt describing what to look for, and emails him if something is wrong. His framing was that an agent is simply a model with a harness in a loop, comparable to a mind rebooting each morning. He pinned a post on X about the shift and wondered what frontier labs are doing with models running nonstop.

His slide describes the loop as wake on a timer, sweep (auth logs, listeners, changed binaries, certs), compare against yesterday's baseline, and report, paging him only when it matters. The engine is inexpensive, capable models via OpenRouter at cents per sweep. The guardrails are the same scoped, logged, revocable pattern, read-only on his own hosts, with a human deciding what happens next.

### Red-team experiment

To see the other side, he built a Kali box, loaded it with offensive tooling, and gave open Chinese models an aggressive system prompt to attack two of his own machines, both with Claude defending. Kimi K3 did the attacking and GLM 5.3 wrote the report, which Claude then turned into a third video. What the video showed before the transcript ends:

1. **Reconnaissance.** Certificate transparency logs, a subdomain tool and a 160-guess wordlist surfaced the hosts. Mail and relay hostnames resolved straight past the CDN to the origin, and the DNS zone published a hard-fail SPF record naming that origin plus a quarantine policy.
2. **A tight surface.** Zone transfer and open relay were refused, config and secrets paths returned 403, 10 protected endpoints returned 401, and a scan of all 65,000 ports found only SSH and mail open. The mail host presented a certificate for a different product, revealing two companies on one machine.
3. **Web flaws.** On a voting platform, an account could sign in despite a failed verification link and cast a counted vote. A display name containing markup came back unescaped inside the platform's own verification email.
4. **Mail-server abuse.** A bare line feed ended an SMTP data phase early, so the remaining bytes were processed as a second message (SMTP smuggling). Two queue IDs came from one transaction, with the second recipient never named in the envelope.
5. **Payoff.** The video opens with a forged message sitting in the company's own inbox that the server had accepted 53 minutes earlier. The transcript ends as the agent sends a message claiming to come from the company's admin address, so the final outcome and how the Claude defenders fared are not captured.

The deck's slide for this section sets the lab up as authorized scope (owned targets only), an agent on an isolated Kali box, every command recorded as an evidence trail, a narrated replay, and an unattended scheduled run that reports at the end. The video is titled "Nobody Signed Off" (3:11). One frame, at +43 min 28 s, is labeled SMTP smuggling and marked crossed.

### Agents doing compliance work (from the slides)

The slide's flow: continuous control monitoring (Vanta, always on), an agent pulling control status and evidence via API, mapping to frameworks (ISO 27001, state rules, regulator questionnaires), drafting an evidence-linked response section by section, and a human signing so accountability stays with the company. His example was a new state data-security law for money transmitters: the agent read the bill and mapped every section to existing controls and evidence, and he reports a regulator-ready response in an afternoon rather than a few weeks.

### Where he still keeps a human (from the slides)

| Task | Two years ago | Today |
| --- | --- | --- |
| Reading logs and building timelines | Human | Agent |
| Routine hardening sweeps | Human | Agent, on a timer |
| Compliance evidence and regulatory drafts | Human | Agent drafts |
| Triage: is this real? | Human | Agent plus human |
| Confirming a finding | Human | Agent, nobody reviews |
| Changes to production | Human | Human |
| Granting and revoking access | Human | Human |

### The outlook: "p(bloom)" (from the slides)

Part 4 is his case for optimism, and it is argument rather than operational guidance.

- **Ever-tighter loops.** Defense, forensics and compliance nest around what he calls an autonomous immune system, improving along four lines: knowledge, capability, wakefulness (waking on signals, not schedules) and circumspection (knowing its uncertainty and asking before acting).
- **Biology as precedent.** Drawing on his second book, The Oldest War (with Tana von Kepler, 220 citations), he notes that bacteria have defended against viruses for four billion years and that 150+ defense systems have been found since 2018. He maps CRISPR memory to shared threat memory, alarms that cannot be dismissed to an end of alert fatigue, self-sacrificing cells to hosts that isolate themselves to save the fleet, and overlapping defenses to defense in depth.
- **The core claim.** There will not be one AI; the immune system for AI is other AIs. If one of a million intelligences goes rogue, why assume the other 999,999 just watch?
- **Three reasons for optimism.** Intelligence brings context (the paperclip maximizer is godlike and idiotic at once); abundance beats scarcity; repeated games reward cooperation. He closes with "Not destiny," a possibility worth engineering toward with guardrails in infrastructure, and a final question: why would they kill their parents?

### His suggested next steps (from the slides)

- **Immediate:** write a one-page AI agent policy from the six elements below; build a read-only forensic sudoers profile and test it against GTFOBins; run one agent-assisted investigation on a lab host this month.
- **Longer term:** make every agent session attributable and replayable (sudo I/O logs); move routine hardening sweeps to a scheduled agent with human escalation; connect your GRC platform's API to an agent for evidence and reporting; run a tabletop exercise with an AI agent as a responder.

## Controls and policy guidance

These are the practices Lopin described or demonstrated for letting an agent touch servers. The deck gives a six-element policy outline, listed below; the full policy language was deferred to the discussion period, which the transcript does not include.

- **Start with low blast radius.** Pick a host with a hot backup, no PII, and high developer value from log and performance analysis.
- **Dedicated identity.** Give the agent its own non-root user. Credentials do not carry over between sessions: his early password was reset each time, and later access used a time-limited SSH key.
- **Declare before acting.** The agent states the actions it needs, humans review them, and only those are installed as scoped sudo.
- **Constrain arguments, not only commands.** Tools like `find` (with `-exec`) can run arbitrary sudo commands. The class of binaries that can spawn shells or run commands is publicly catalogued as GTFOBins, which his slides name explicitly. He suggested handing such a list to the agent and writing it into policy.
- **Log everything.** Claude's session logs are easy to parse, so reports of exact agent steps can be generated, and another agent can replay them.
- **Independent review.** Have a different model audit the log while told a hostile entity may have been on the machine, so it does not assume good intent.
- **Read-only by system prompt.** Current models will hold a look-but-don't-touch instruction even when the operator later tries to relax it mid-session. He expects this behavior to keep changing.
- **Protect secrets in transit.** The incident video masked long tokens before display, inspected key files only by size and structure, and wrote revoke commands before requesting access.
- **Write the policy for agents.** Policies that only cover pasting data into a chat interface are behind policies that address agentic tools such as Claude Code or OpenClaw.
- **Hold the boundary.** His company's line is no agent resident on servers, with agents operating from admin workstations.

**Allow-list rules from his "escape hatches" slide.** Use absolute paths with fixed arguments, NOEXEC on every entry, no pagers, editors or interpreters, a check of every entry against GTFOBins, and pipe and filter as the unprivileged user. His examples of commands that look read-only but are not: find with -exec, less, awk and journalctl, each able to spawn a shell. His reasoning: an agent will find the escape hatch for the same reason it is useful, because it knows every flag of every tool.

**His AI usage policy, six elements (from the slide):**

- **Approved tools and accounts.** Business terms only; no personal accounts on company data.
- **Data classification gate.** No customer PII or KYC data in prompts.
- **Vendor review.** Retention, training use, sub-processors and SLA, reviewed before first use.
- **Connect, don't install.** On corporate assets, temporary scoped access only.
- **Attribution and logging.** Every agent session tied to a named human.
- **Human approval for change.** Agents propose; people apply to production.

## Audience polls and discussion

Lopin said his reason for submitting the talk was to learn what others are doing, and he planned a Q&A and brainstorm at the end. His second slide invites anyone running agents harder, wider, or with less supervision than he does to speak up in Q&A, and the closing slide repeats the ask.

| Prompt | What he reported |
| --- | --- |
| Does your organization allow AI agent shell access to production systems? Options: broadly; scoped and time-limited; non-production only; prohibited by policy; no policy yet; not sure. | About 10% appeared to answer "Yes, broadly". More respondents than he expected reported complete prohibition or an open question. |
| Do you have a written AI usage policy that covers agentic AI tools? Options: yes, agents specifically; yes, chat-style AI only; in progress; no. | Some in the room did. |
| Within that poll: does the policy cover agents specifically (Claude Code, OpenClaw), or only chat-style AI? | Some said yes. He noted that such policies are further ahead than chat-only ones. |

The question-and-answer and brainstorm portion falls after the transcript ends. He said he was curious where other organizations draw the line on agents in production and whether their AI policies cover agentic tools.

## My assessment (not the speaker's)

The talk is a practitioner's account, useful for its concrete control choices, but it is one environment's anecdotes rather than evidence. Points worth stress-testing:

- **Untrusted input reaches the agent.** The forensics case had Claude reading attacker-controlled content (web shell files, logs, headers). He did not describe prompt-injection defenses for an agent with sudo, and a compromised host is exactly where that matters.
- **"AI-free servers" is a framing, not a boundary.** An agent holding a scoped sudo allowlist over SSH has real access to the host. The control that counts is the allowlist's strength, and he himself showed how `find` defeats a loose one.
- **Log review by a second model is not deterministic.** It adds a useful signal but is not a substitute for tamper-resistant logging outside the agent's reach, which he did not address.
- **Secrets exposure.** Early use involved giving the agent a password, and the incident video handled production license and server keys. Where those transcripts and logs are retained was not covered.
- **Open outcomes.** The red-team result and the audit-policy specifics fall in the part of the session the transcript lacks, so any claims about defender performance remain unverified.

Points added after reading the deck:

- **The 450x figure does not reconcile with its own numbers.** 3 h 47 min against 3 to 5 days is roughly 19x to 32x, not 450x. The slide cites his own book as the source, so the basis (different baseline, cost, or effort) needs checking before anyone repeats it.
- **"Human signs" versus "nobody reviews."** The slides say agents propose and people apply to production, yet his table lists confirming a finding as "agent, nobody reviews" and the red-team run is unattended. That may be a deliberate stance, but it means findings on that path get no human check.
- **Endpoint rule versus workstation model.** The decision slide bars agent installs on corporate endpoints over vendor data-handling terms, while the production-server model has the agent running from the operator's workstation. Where the agent runs, and where session data lands, is worth clarifying in Q&A.
- **NOEXEC is best-effort.** It limits what an allowed binary can launch but is not a complete boundary, so the fixed arguments and the GTFOBins review are doing most of the work.
- **The p(bloom) outlook is a belief, not a control.** The argument that other AIs form the immune system for AI assumes independent, uncompromised overseers. His operational guardrails (infrastructure-level scoping, logging, revocation) are the part that can be tested.

The slides give only a six-element policy outline, so the full policy text, and the result of the red-team run, remain the first things to obtain.
