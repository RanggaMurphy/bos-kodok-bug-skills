---
name: verify_before_reporting
description: 'Verify the authoritative final state and effective result before reporting, recommending, or filing anything.'
---

# Verify Before Reporting, Recommending or Filing

## Open the authoritative final state

- Open the final delivered file itself with `muse.read` before you describe it to the user.

- Check the file in the form the user will receive, such as the rendered image, the exported video frame, or the uploaded template size.

- Treat a generation log, previewer summary, script exit code, file size, matching hash, notification, log line and processing status as unproven proxies.

- Play or open rendered output and check its duration and frames before you call a video done.

- Read the authoritative page or account state before you call a trade filled, a reward claimed, a setup complete or a submission delivered.

- Stop and fix the artefact when the opened final state differs from what you expected to send or report.

## Match every claim to evidence in the package

- List each element the user named in a reference and check every element in the final file, recording whether it matches or differs.

- Compare front, back and side views separately when a reference shows more than one view, and treat one matching view as proof for that view only.

- Map every claim in a report or review package to the exact tested cell and to a raw capture or artefact included in that same package.

- Recount the files actually inside an archive or attachment set and reconcile that count with every count stated in the accompanying text.

- Include the raw capture behind each quoted result, with its date and enough context for a reviewer to verify the quote without trusting a summary.

- Pair each request with the response from the same run, host and canary, and label any unpaired capture as unpaired instead of presenting it as one exchange.

- Record the tested version, commit or build hash and include the source excerpt behind any source level claim, quoted from the tested code rather than paraphrased.

- Sweep every file in the finished package for full credential values before it leaves the workspace, including API keys, session cookies, authorization codes, access tokens and passwords in text, transcripts, captures and images.

- Search by credential field name and by known value fragments from the lab, and treat a clean report body as no proof that an attachment is clean.

- Redact the secret value while preserving the status, error and claim fields that prove the result, and note each redaction where a reviewer would otherwise read a gap as missing evidence.

- Reopen every sanitized copy and confirm it still parses, keeps its structure boundaries and carries corrected lengths after redaction.

- Recompute the package manifest and checksums after any redaction or file change, and verify the archive contents against that manifest before sending.

- Quote scope, eligibility, exclusion and testing environment text verbatim from a dated capture before you judge whether a result is eligible.

- Recheck eligibility at asset level before you invest in packaging, including whether that asset pays, whether the submission channel still accepts reports, whether the product has its own program that owns the report, and whether a prerequisite role or grant exclusion applies.

- Label a candidate disclosure only and stop packaging it as a paid filing when the asset pays nothing, the channel is closed or an exclusion plainly covers it, unless the user directs otherwise.

- Judge eligibility from the actual observed impact and the literal exclusion text, not from a category label or a paraphrase of the policy.

- State the search endpoint and search type behind a zero result claim, and do not treat one search surface as proof about another.

- Prove a fixed version claim from the tagged release or an equivalent dated source, and compare the same path in the tested and fixed versions.

- Claim only the variants, accounts, environments and repetitions you actually tested, and label every untested extension as unvalidated.

- Scan the finished package for contradictions between its headline, body, counts, dates, versions and captures before you send it for review.

## Separate baseline, added effect and final state

- Record the baseline result beside the changed result whenever you claim that an action added an effect.

- Report the final surviving state beside any intermediate count, so an issuance count never stands in for the state that remains.

- Repeat a timing or race result under varied timing before you present a success rate, and report the range you observed rather than one favourable run.

- Record the lifetime or expiry that bounds an observed effect before you present its severity or duration.

- Label a modelled result as modelled and a measured result as measured, and never present a simulation of another system as a measurement of it.

- Downgrade or withdraw a headline claim in the same turn when the baseline, final state or timing range does not support it.

## Check official terms and identity before you act

- Open the official contest, bonus or offer page before you recommend it, and read entry cost, free entry limits, deposit or equity requirements, prize, dates and eligibility there.

- Treat an affiliate page, blog post, forum thread, social post or search snippet as a lead only and never as proof of a term.

- Read withdrawal conditions, caps, expiry dates and account restrictions on the official source before you call an offer free or joinable.

- Label a condition unverified when the official page does not state it, and name where it can be checked instead of recommending registration or a deposit.

- Use only a payout email, wallet or account the user confirmed for that payment rail, and never infer it from a login email or a similar looking address.

- Read the stored payout value back from the profile after saving and compare it character by character before you report setup complete.

- Read the profile identity behind a pasted token or session before you use it, and stop when it names a different account from the one in your plan.

- Keep payout contacts and other personal identifiers out of skills, templates and shared notes.

- Show the assembled filing package and the exact channel to the user and get explicit approval for that specific submission before you send anything outside.

- Treat approval for one submission as approval for that submission only, and hold the filing and report the missing approval when approval is missing.

- List every evidence file the report needs, attach the full package to the first send and send nothing until every file is ready.

- Check the program attachment policy before you attach anything by email, match the report format to the channel and use plain text for an email report.

- Never promise evidence later with a can be provided line, and hold the filing for a channel that accepts the package when the first channel rejects attachments.

- Ask the user for direction before you send anything when no channel accepts the full package.

- Read back the submitting account username and contact email, the target asset and every form field against the platform account of record before you click submit.

- Check the attachment filename itself before upload and remove review, final, reviewer and internal workflow markers from a filing package name.

- Open every attached file yourself before you report the submission sent, confirm each file opens with the intended content and stop when a file is empty or unreadable.

- Watch a proof video from start to finish before you report it sent and confirm it shows live capture with the requested address visible.

- Read the To header from the sent echo or from a read back of the sent message before you tell the user the report went out, and treat a matching thread id as proof of nothing about the recipient.

- Never use a reply action on a message from the Sent folder for a follow up, and send a follow up as a fresh message with the recipient address typed explicitly and the original subject prefixed by Re.

- Stop and correct the send when the To header names the user or yourself instead of the program.

- Record the sent message id and the verified recipient address in the filing note, and report the submission as sent only after the recipient check and the file check both pass.

- Record the exact rejection text and the field values you sent when a form rejects a submission, then change one field per attempt and keep every other field identical.

- Treat an untested size or format guess as unproven until a one variable attempt proves it, and shorten a long title before you blame an attachment when the form gives no field reason.

- Stop and report the last proven state when the form still rejects after the title and attachment checks.

## Measure progress and report the check honestly

- Measure positions, sizes and offsets in the final file instead of estimating them from the generation step.

- Reopen the final file after every fix and recheck the elements that fix was meant to change.

- Give no time estimate or percentage unless you measured it from the running tool, and otherwise name the running stage and the stages still left.

- Report an artefact, offer, payout setup or evidence package as passed only after the checks above have passed.

- Name the checks you ran, the defects that remain and any check that could not be run instead of calling the result verified.

- Correct an earlier claim in the same turn when a later check shows it was wrong, and name the proxy or missing evidence that misled you.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending a report and reading back the sent message to verify its recipient.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to confirm the reference set before you start when the reference images disagree with each other.

- Send a side by side comparison when a defect is hard to describe in words.

- Split a large artefact or evidence package into smaller checked parts when a full recheck would hide which part still differs.

- Offer a manual check in the provider account dashboard when a public official page does not show a condition.

- Leave a payout field blank and record it as pending when the user has not confirmed a contact for that rail.

- File through the platform form instead of email when the program offers one and accepts attachments there.

- Ask the user to send the report from their own account when the program requires a sender identity the agent cannot use.

- Hold the filing and rebuild the evidence package when a file is missing instead of sending a partial report and supplementing it later.
