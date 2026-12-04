# Build a Litmas PB Report in the Master Format

## Protect the master format before you edit

- Download the latest version of the Drive file before you edit it so you never overwrite a change the user made in Drive.

- Check the format identity of the file you will upload by comparing its paragraph count and its first paragraph and its heading styles with the master format before you upload it.

- Build the report from a copy of the master format and never upload a draft written in another format into the master format file in Drive.

- Keep a local backup of the pristine master format and rebuild from that backup when the Drive master has lost its styles.

- Use [Develop Litmas Points into Storytelling Sentences](~/workspace/custom-skills/litmas_paraphrase/SKILL.md) instead when the user asks only for a paraphrase and not for a document build.

## Capture dictated data silently in a voice call

- Let the user speak first and save each dictated fact silently while the user is still dictating.

- Reply only with 'Oke' or 'Siap, guru' and only after the user says to continue.

- Read back no dictated fact and give no summary or explanation in the middle of a dictation.

- Copy every name and date and number exactly as the user spelled it and change a value only when the user corrects it.

- Ask about an unclear name or date only after the user says to continue and ask for the exact spelling instead of guessing it.

## Apply the standing Litmas format rules

- Parse every stated sentence length into total months and use Pembebasan Bersyarat only when the total is more than 18 months and Cuti Bersyarat when the total is 18 months or less.

- Use Arial 11 with all text black and every Bab and Subbab heading bold and italic only for foreign words when that is the format the user set for the report.

- Use a space after the colon in biodata lines and never a tab after the colon.

- Write the marriage history and similar narrative sections in the voice of the report writer with the client as the subject and never in the voice of the guarantor.

- Invent no identity fact and no date and no family fact that is not in the draft or in the dictation and tell the user which facts are still missing instead of filling them.

- Check any subtraction in the file against its source numbers before you report the result as verified.

## Verify before you upload and report

- Rebuild the file only from the current master when the user replaces the master and replace only the changed block while keeping the rest of the filled content intact.

- Re-download the uploaded file and check its paragraph count and table count and heading bold count and text colour before you say the work is done.

- Say the file is updated only after the re-download confirms the format and the filled data and say which check is still pending while any check is still pending.

- Download the Drive version again when the user edits in Drive while you work and keep the sentence the user added while you repair any damaged paragraph from your last good copy.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the user files and saving finished ones.

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading and editing the user documents in place.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to name the master format first when more than one master format exists in Drive.

- Build one section at a time and verify it before you move to the next section when the report is long.

- Keep the build script and the local backup beside the report so the next rebuild starts from the same verified base.
