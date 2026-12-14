---
name: ssrf-render-hunt
description: 'Hunt SSRF in server-side rendering surfaces, scope-first, with canary and internal-reachability controls.'
---

# Hunt SSRF in server-side rendering

## Confirm scope first

- Test only targets inside an authorized bug bounty program and read the program rules and out of scope list before touching anything.

- Stop when the program forbids SSRF testing or automated scanning and record the program name, the scope, and the rules in the working notes.

- Treat this method as learned from a public writeup. Muse has not tested it on a live program yet.

## Map the render surface

- List features that render user input on the server, such as thumbnail generators, template previews, PDF export, social cards, link unfurl, image proxies, document converters, and markdown preview.

- Check each feature for where it fetches remote URLs, such as img, iframe, link, video, CSS, and redirects, and prioritize features that accept raw HTML or a URL parameter.

## Detect SSRF with a collaborator

- Point the feature at a collaborator URL you control and watch for the callback to confirm the fetch happens on the server.

- Check the callback IP, user agent, and timing to confirm it comes from the server rather than the browser.

- Test internal destinations only after a callback proves server side fetching, using the cloud metadata address, localhost, and internal hostnames, and keep every request inside the authorized scope.

## Beat mixed content blocking with a redirect chain

- When the renderer loads the template over HTTPS, a plain HTTP frame gets blocked as mixed content, so move the top level page to HTTP first.

- Use an inline script redirect to an HTTPS URL you control, answer that with a 302 to the same host over HTTP, and frame the internal HTTP destination from the HTTP page.

- Verify each hop in the collaborator logs before moving on to the next step.

## Read the response through the rendered image

- When the only output is a downscaled image, enlarge the framed content with a CSS scale transform so each output pixel covers about 1.5 source pixels or less.

- Crop the view with an overflow hidden wrapper and shift the window with translate in steps equal to the visible window, requesting one tile per step.

- Give each tile request a distinct title so tiles do not overwrite each other, then stitch the tiles in order to rebuild the full text.

## Prove impact without taking real data

- Stop at proof that the server fetched the internal address and returned its content and read only enough to confirm the finding.

- Never download credentials, session tokens, or database contents and never use a retrieved credential.

- Record the evidence, such as request logs, tiles, and the stitched image, for the report.

## Write the report

- Name the vulnerable endpoint, the input that triggers it, and the exact chain, and attach the stitched evidence and the collaborator log.

- State the impact in plain terms, such as what an attacker could reach, and propose fixes like network isolation, IMDSv2, no client HTML rendering, and a minimal IAM role.

- Submit through the program channel and follow its disclosure rules.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [HackerOne](https://www.hackerone.com/) for finding bug bounty programs and reading disclosed SSRF reports. Carry the program scope into any browser task and verify the scope before testing.

- [Bugcrowd](https://www.bugcrowd.com/) for finding bug bounty programs. Carry the program scope into any browser task and verify the scope before testing.

- [Mastomi SSRF writeup](https://mastomi.id/articles/2026-12/ssrf-in-thumbnail-generator-zoom-and-stitch) for the original case this method comes from. Read it for the full chain and the numbers behind the zoom math.

## Alternatives for better results

- When a program forbids SSRF testing, hunt the same render surface for other issues, such as stored XSS in previews, open redirect, and information disclosure in error pages.

- When the renderer blocks redirects, test direct URL parameters and CSS imports before building the chain.

- Compare the finding with disclosed reports on the same platform to price the severity before submitting.
