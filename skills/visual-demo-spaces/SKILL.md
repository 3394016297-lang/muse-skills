# Visual Demo Spaces and Digital Twins

## Ground the scene in the reference

- Extract the equipment, colors, layout and step order from the user's photos or description before building, and keep the process in that order.

- Separate topology, orientation and annotation before building. Topology is what docks to what, which way material flows and whether lines run parallel or perpendicular. Orientation is where each station sits left, right and in depth from the user's viewpoint. Annotation is the arrows and notes drawn on a sketch to instruct you, which stay out of the scene unless the user asks for that label in it.

- Name the equipment type of every zone, not only its position. A zone on a sketch can be a table, a conveyor, a rack or a fixture plate, and those behave differently. Check the photos or video frames for belts, fixtures and movement to settle which one it is, and say the type back to the user in your acknowledgement so a wrong reading can be caught before the build, not after it.

- Pin every direction word to a reference frame before building. Words like front, back, left, right, transverse or sideways settle nothing until you name what they are relative to, because the same word can mean along a line from the user's viewpoint or across it. Restate the layout as a top down axis map in your acknowledgement: which way each line runs and which end is first, which stations share one centreline, which pair of ports face each other on one straight line, and the distance between docking points. Echoing the user's direction word back is not a reading of it.

- State a moving vehicle's travel axis separately from its load transfer axis. A cart can carry a belt that points at both docking ports while travelling along that same line, or travel across it, and those are different scenes. Name both axes and whether they are the same line or perpendicular. When two readings of the user's words give different travel axes and the photos do not settle it, ask one short question phrased by endpoints before building, since guessing here costs a full rebuild.

- Treat video as the authority on orientation when it disagrees with a sketch or a still photo. A sketch flattens depth, so a row drawn vertically may run away from the viewer in the room, and a vehicle drawn between two stations may dock to each end in turn rather than sit between them.

- Open on the viewpoint the user pointed at. When they give a layout sketch or a filming position and ask to see that arrangement on entry, set the default camera to match it instead of a generic isometric angle that rotates their layout.

- Keep real distances the user gives, even approximately, instead of compressing stations together to fit the frame. Show the distance as a hideable label when it matters to the layout. When the user asks to stretch a gap in the scene for visibility, label both numbers, the real distance and the added scene distance, so the stretched scene never overwrites the real measurement.

- Model the recognizable shapes and colors first. Detail that does not help the user identify a station or follow the flow can wait.

- Give a process demo play and pause, single step and speed controls, plus one tap views for the whole scene and each main station when the scene has distinct stations.

- Sync any step panel with the model state so each step shows its condition, action and completion signal together.

- Split the signal panel by module once the scene has several stations. Give an overview page plus one page per station, each showing only that station's state, steps and signal buttons, instead of one long list for the whole line. These pages are the station views, and switching pages moves the camera to that station and never resets the process or the counters.

## Build a twin as a state machine, not a video

- Decide early whether the user wants a fixed demonstration or a digital twin driven by real equipment. Words like sync, real signal, sensor, PLC or putting it in their own website mean the second, even when the first version was an animation.

- Drive a twin by named signals and states. Each signal runs one step, then the model holds that state and waits for the next signal instead of playing through on a timeline. Keep an auto simulation mode beside the manual signal panel so the user can still watch the whole cycle.

- Model interlocks as explicit wait states, not as pauses in an animation. When one machine must wait for another to arrive, a sensor to trigger or a counter to fill, show what it is waiting for in the status panel, and refuse or ignore a step signal that arrives before its condition is met.

- Keep selectable targets, queues and counts as real state. Selecting a storage location, tray or station aligns the moving equipment to it, completing a step updates occupancy and counters, and reset restores the starting state exactly.

- Model more than one item in flight when the real line carries several. A downstream station that is occupied holds the next item at its upstream stopper or sensor, release happens in order once the downstream item clears, and empty carriers go to their recycle point and increment its count instead of disappearing.

- Leave a station the user has not described yet in a named waiting state. Do not invent its process to complete the cycle. When a demo needs a default the user has not set, such as which target zone an item goes to, make it selectable and label it as a default rather than presenting it as the real rule.

- Put every duration in one visible config. Use the user's measured delay and run times exactly and separately when they give them, label invented durations as adjustable placeholders rather than measured values, and let a demo speed multiplier change playback without changing the default real-time values.

- Reserve the external interface before the user has real data to send. Offer a same-page JavaScript API for sending signals and setting continuous values such as position and extension, `postMessage` for an embedding page, a WebSocket entry for a signal server, and an embed mode that shows only the model. Document the signal names and message shape in the page itself.

- Treat an exported single file HTML as a snapshot that goes stale with the next edit. Re-export the latest version before the user deploys it to their website and warn them not to deploy an earlier export, and say whether the model is procedural geometry in the page or a separate model file they can reuse.

- Never overwrite an export the user already has when a second version follows. Give each version its own filename that says what it is, such as before-change equipment layout versus proposed redesign, because two downloads with one name cannot be told apart and the later file silently replaces the earlier one on disk.

- When the export goes to an outside reviewer or another AI for ideas or critique, ship a short brief beside it. State the equipment and constraints, which parts are the user's confirmed process and which are your proposal, and the exact questions the reviewer should answer. Warn that the reviewer may not be able to run the page's 3D, and offer screenshots and site photos as the fallback evidence. Send the unmodified layout when you want their own ideas, so your proposal does not anchor them, and the proposal version when you want it critiqued.

## Repurpose an existing line to a new process

- Map every existing station from its old role to its new role before building, and check the proposal uses only equipment the user already has when that is the constraint. Name any added item explicitly, even a low cost fixture, label or bin, so a hidden purchase does not slip into a no-new-equipment design.

- Tie each change to the real problem it solves when the user asks for a design that mirrors a real workplace. Show the problem and the countermeasure together in the overview, instead of presenting new zones and flow arrows with no reason behind them.

- Keep your redesign labelled as a proposal until the user confirms it. Zone assignments, reversed flow direction and branch handling that you invented go in the acknowledgement, the overview and the export brief as proposed, with the assumptions the user still has to check, and never get reported later as the user's settled process.

- Model an inspection or quality step as a branch with its own interlock, not as a pass-through. Nothing releases downstream before a result exists, a pass goes to its storage or outbound path, a fail goes to a physically separate isolation area with its alarm state, and the two paths never share a zone where good and bad items could mix.

- Bind identity to location when traceability is part of the design. Give each item an ID, record which storage slot or zone holds it, show processed, pass and fail counts with the pass rate, and clear the binding on reset along with the counters.

## Keep the subject visible

- Treat labels, numbers and annotation layers as overlays that must never hide the equipment they describe, especially on a phone screen.

- Default every label class to small and semi-transparent, and keep labels from overlapping each other at the opening view.

- Add a separate show and hide toggle for each label class, plus one hide all control that leaves only the clean scene for screenshots and recording.

- Keep toggle state unchanged when the user switches views, plays the animation or steps through the process.

- Put the toggles in a corner with touch targets large enough to tap on a phone, away from the center of the scene.

- Check the opening view at a phone size before delivery. If a label covers its subject there, shrink it, move it or default that class to hidden.

## Keep heavy scenes responsive

- Merge static geometry where the scene allows it, and adapt pixel ratio and shadows to the device instead of rendering every device at full quality.

- Delay heavy rendering until the page shell and controls are usable, so a slow first frame does not look like a failed page.

- Prefer a lighter scene that animates smoothly on the user's phone over extra geometry that only looks better on a desktop.

## Verify what you claim

- Verify at a phone viewport first when the user will open the Space on a phone, including that the animation plays and each toggle hides and restores its layer.

- Verify the geometry, not only the sequence. On a straight run between docking points, check that the vehicle changes position only along its intended travel axis with the other axis constant. Check that docking centrelines that should align are equal, and that zone order along a line matches the axis map from the acknowledgement. A cycle that completes on the wrong axis is a failed build, however clean the interlocks are.

- Verify a twin by walking it signal by signal through one full cycle, then running the auto simulation to completion. Include the negative case where a step is sent before its interlock condition is met, the counter or queue reaching its target, a second item waiting and then releasing in order, and reset restoring occupancy, counters and positions. When the process branches on an inspection result, drive both branches to their endpoints and confirm a release sent before any result is refused, the fail path never enters storage, and reset clears the item to slot binding.

- Drive verification programmatically when the probe stalls the animation. Background pages can throttle frame callbacks so an auto run at demo speed never finishes in the probe even though the page works. Send the signals directly or run a headless browser at a phone viewport, and report which route actually completed the cycle.

- Separate code level checks from live integration in the report. Finding the API, `postMessage` listener and WebSocket entry in the code does not prove a real external page or signal server can drive the model, so name that as unverified until it is tested against one.

- Expect automated screenshot checks of heavy 3D pages to time out under software rendering. A timeout there is not proof the page failed, and it is not proof the page works either.

- Fall back to a single session probe or code level checks when the screenshot audit times out, and say plainly which parts remain unverified, such as desktop rendering, drag rotation or tap picking.

- Ask the user to test the gestures the probe could not drive, and name the exact spot to look at when they reported a problem before.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build a 2D step diagram instead when the user only needs the sequence explained and a 3D scene would add load time without adding understanding.
