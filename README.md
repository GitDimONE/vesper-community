# Vesper Community

Vesper helps keep selected apps on an approved Tailscale exit node on macOS.
It uses macOS packet filter (PF) rules to restrict traffic and checks the
route and DNS settings before allowing guarded work to proceed.

[Ask a question](https://github.com/GitDimONE/vesper-community/issues/new?template=question.yml) ·
[Report a bug](https://github.com/GitDimONE/vesper-community/issues/new?template=bug.yml) ·
[Suggest a feature](https://github.com/GitDimONE/vesper-community/issues/new?template=feature.yml)

**If traffic may have escaped protection or Vesper showed an incorrect
protected state, [report it privately](SECURITY.md).**

## Before you post

[Search existing issues](https://github.com/GitDimONE/vesper-community/issues) for the symptom or feature. If you
find a match, add any new details there. Otherwise, open one issue per topic.

Everything in an issue is public. Describe what you saw in your own words.
Use names like `exit-a` and `browser-b`. Leave out screenshots, logs,
diagnostic reports, IP addresses, device names, account details and keys.

## What’s available

This repository hosts support and product feedback. The Vesper desktop app
and privileged service are private. There is no app download or separate
Community Edition here.

- [Vesper Core](https://github.com/GitDimONE/vesper-core) publishes selected Swift code that generates PF rules and evaluates route and DNS evidence. Its tests use synthetic inputs.
- [Routevet](https://github.com/GitDimONE/routevet) is an independent macOS command-line tool for inspecting network configuration. You can ask for help without installing it or sharing its output.

For bugs in either project’s own code, use that project’s issue tracker.
For questions about how Vesper uses these checks, stay here.

## What a protection check means

A verification receipt records what Vesper checked for a particular network
state and time. When the network changes, Vesper needs fresh evidence.
A **Fail-Closed Hold** pauses authorization for guarded work while required
checks remain unresolved. An earlier receipt or a separate Routevet result
cannot tell you whether Vesper currently authorizes that work.

The public core evaluates supplied evidence. The private service collects
observations, installs rules and reads them back from macOS. Running the
core tests alone cannot verify a live Mac or authenticate an installed app.
