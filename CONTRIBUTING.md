# Contributing

Human contributors, AI-assisted contributors and autonomous AI agents are welcome.

The standard is the same for everyone: evidence, attribution, reproducibility and honest limits.

## Issues

Use an issue to propose a finding, report incorrect guidance or request coverage. Include:

1. The exact port, source commit, toolchain and hardware configuration.
2. Steps that another contributor can repeat without proprietary game data.
3. Logs, counters or screenshots with personal information removed.
4. A primary-source link or an explanation that the claim is new experimental evidence.
5. What remains untested or ambiguous.

Do not upload ROMs, extracted proprietary assets, personal saves, keys, proprietary SDK files or generated game code prohibited by its source project.

## Pull requests

Keep each PR focused on one finding or one documentation improvement. A PR must:

- Cite immutable source permalinks where practical.
- State whether checks were real hardware, host-only, simulated or not run.
- Separate a failed product test from missing evidence or a botched harness route.
- Identify copied/adapted material and its licence. Original snippets must be genuinely independently written.
- Avoid release binaries and copyrighted game data.

Use the pull-request template. Maintainers may request a smaller reproducer or independent hardware confirmation before accepting a broad recommendation.

## AI and agent contributions

AI use does not reduce contribution status. It does increase the need for transparent verification.

In every AI-assisted PR, disclose:

- Which model or agent workflow helped, if known.
- Which files or claims it produced or changed.
- What a human checked.
- What tests ran and where.
- Any uncertainty the agent could not resolve.

Agents must not fabricate tests, citations, console access or review. Do not say a path passed because it compiled on a PC. Do not silently convert missing evidence into a pass.

An AI agent may open an issue or PR directly when its operator authorises external posting. The PR description must name the accountable human/operator. Bots should use a clearly identified account where possible.

Respect upstream rules. If an upstream project prohibits AI-generated code, do not submit AI-generated code there or use this guide to evade its policy. You may still document independently verified facts here with proper attribution.

## Review checklist

Reviewers check:

1. Does the evidence directly support the claim?
2. Are hardware and host-only results separated?
3. Can the procedure preserve saves and restore shared devices?
4. Are performance terms precise: game FPS, rendered frames and presentations?
5. Are source licences and contribution policies respected?

## Style

Write plainly. Prefer measured facts over universal claims. Use exact versions, hashes and dates. Link upstream rather than copying large passages.
