# Persona Scheme Spaces

## Start from what each scheme must feed

- Find the downstream tool or skill each asset feeds before designing the form. Read the installed skill the user names, or find it with `muse.skill_search`, and list every input it requires beside the upload it pairs with.

- Build the complete pack for one scheme, not an upload shell. A voice cloning pack needs the reference clip and the exact words spoken in it, character for character, plus any duration or cleanliness limits the cloning tool sets. An avatar pack needs enough reference images to show the details that matter, not only one portrait.

- Show completeness on each scheme card and on the stage. Name the missing piece in plain words, such as recording present but its transcript missing, so an incomplete scheme never looks ready to use.

- Keep the paired pieces exportable together. Offer one tap copying of the transcript and a way to hand the clip, its transcript and the chosen images to the downstream tool as one set, instead of making the user reassemble them from separate screens.

- Offer a short sample script sized to the required clip length, with a record against this text flow. Filling the script in first and recording to it prevents a transcript that only roughly matches the audio.

## Hold several images per scheme

- Accept several images in one selection for one scheme. Let the user add more later, remove one without removing the scheme, and see thumbnails of all of them on the stage.

- Give each image a short role the user can edit, such as front, side or clothing detail, and let one image be the cover shown on the card. The roles are what make a multi image set usable as reference material rather than a pile of uploads.

- Preserve schemes the user already saved when the shape changes. Migrate a single image scheme into the multi image list with that image as its cover, and verify the migrated scheme still displays before reporting the change done.

## Switch the whole scheme at once

- Treat selecting a scheme as one switch. The cover and image set on the stage, the voice clip and its transcript change together, and the active scheme is marked clearly on its card.

- Keep naming, renaming, editing and deleting per scheme, and confirm before deleting a scheme the user filled in. Creating a new scheme never overwrites the active one.

- Leave the choice of scheme to the user. Do not insert a scheme you made as their first or active scheme without their say so, however empty the space looks.

- State the scope of a switch where the user will see it, in the space and in your delivery message. Selecting a scheme changes the stage and preview inside the space only, unless you have verified an integration that also changes the chat avatar or the call voice. Never let an active mark imply the chat identity followed. When the user wants the chat identity changed too, name the separate route for each part, such as sending the cover image into the chat to set the avatar and choosing the voice in voice settings, and offer to walk that route.

## Verify playback and the full pack

- Create a test scheme with at least two labelled images, a voice clip and its transcript, read it back, then edit the transcript, remove one image and delete the test scheme. Check the read back values match what was saved at each step.

- Test voice preview by actually playing it. Create and load the audio element before reading its duration, handle metadata that has not arrived yet, and never let a preview click blank the page or leave the duration stuck at zero.

- Test switching between two schemes and confirm the image set, clip and transcript all follow the selection, including after reopening the space.

- Report a serious verification finding as unfinished work, not as a delivered space. When a check shows preview playback crashing or a saved pack reading back incomplete, fix it or tell the user exactly which action is broken, and never describe that action as working in the delivery message.

- Say which parts the probe could not drive, such as picking real files in a multi file selector or recording from a microphone, and name what the user should try first.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep a single fixed avatar and voice in the profile settings instead when the user never switches. A scheme manager earns its structure only when several named sets or a downstream cloning pack are in play.

- Store the pack as a folder of files with a transcript text file beside the clip when the user mainly needs to hand it to another tool, and add the space when browsing and switching matter.
