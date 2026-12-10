# AFVA ACARS v4: Client modernization brief

**Status: Design direction only.** Improve the existing ACARS experience without discarding the capabilities pilots already rely on. This document does not authorize access to, reuse of, modification of, or distribution of the legacy client.

## Goals

1. Give ACARS a modern, intuitive interface. Make connection, recording, and upload status easy to see at a glance.
2. Integrate with the redesigned AFVA website and server. Use the same pilot membership, schedules, draft flight reports, and final PIREP records instead of making pilots enter the same flight twice.
3. Make optional integrations such as SimBrief available without making them prerequisites for recording or filing a flight.
4. Make the everyday workflow straightforward: **Select flight → Record → Review and submit**.

## Pilot workflow

### Select flight

- Open a draft already started on the website or find a flight in ACARS. Carry the selected flight, leg, planned date, route, and aircraft forward on the same draft.
- Keep the scheduled aircraft by default, whether or not it appears on the pilot's ratings list. Changing aircraft is an explicit, optional choice; filter only the alternate choices to the pilot's rated types.
- If the pilot links a SimBrief briefing, attach it to that particular draft. Never silently replace it with the pilot's latest briefing from another flight.

### Record

- Show simulator connection, active recording, and connection to the AFVA server as separate states. Make interruptions and how to recover from them clear.
- Preserve the simulator integrations and the detailed flight record that make the current client useful, including flight tracks, fuel data, and supported aircraft/system telemetry. Verify the actual supported fields, events, and reconnect behavior with the client owner before changing them.

### Review and submit

- Show what was recorded and let the pilot review the report before submitting. Confirm receipt only after the server accepts it.
- If the upload fails, retain the recorded flight and allow retry. Retrying the same upload must not create a second PIREP or award credit twice.
- Keep submission distinct from staff approval and flight credit.

## Compatibility and approval

- Continue the website work independently. Coordinate with the legacy client owner and get the appropriate permission before accessing or modifying client source or changing how the existing client connects.
- Keep v3 working during the transition. Start with a staging compatibility test using an unmodified v3 client, subject to the owner's approval. Treat any server-side translator as a compatibility step, not a substitute for modernizing the client.
- Before replacing v3, run the same representative flight through both clients. Verify the report and underlying flight data, including the track and available telemetry, plus reconnect and retry. Demo the new flow with and without SimBrief.
- Client framework, supported simulator versions, and cutover timing are separate decisions. No production switch is implied by this brief.
