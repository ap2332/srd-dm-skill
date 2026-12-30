# Save and resume

## Storage

Use a separate private repository that the director authorized. Verify that the repository is private before the first save. Never commit campaign data to the public skill repository.

Do not commit authentication secrets, cookies, tokens, passwords, or personal account details. Do not store hidden model reasoning. Store only necessary fictional state, mechanical records, and factual event summaries.

Use one directory per campaign ID:

| Path | Content |
| --- | --- |
| campaign.json | Configuration, status, edition, start and end conditions |
| public/world.md | World facts and shared events |
| public/characters.json | Character sheets and public resources |
| public/events.jsonl | Public events in order |
| dm/secrets.md | Secret world facts and chapter plans |
| dm/events.jsonl | Private events, director changes, and secret dice |
| dm/channels.json | Player thread references and delivery status |
| dm/runtime.json | Checkpoint, lock, scheduler and pending decision IDs |
| dm/queue.json | Pending events, messages, and actions |

The public directory is public within the game, not on the internet. A character does not automatically know all the information in it.

## State fields

Record these values in campaign.json:

- Schema version, campaign ID, and skill version
- Campaign title, language, SRD edition, and rule sources
- Player IDs, character IDs, and permitted services and models
- Main objective, end condition, and current chapter
- Status: setup, ready, running, paused, complete, or failed
- Turn interval, report interval, and authorized usage budget
- Last committed turn, last report time, and next scheduled time

Store all mutable rules-related facts in the character and world records. Track effects, expiration, event order, and resource use.

In runtime.json, record the last event ID, pending decision, delivery status, lock owner, and lock expiration. Use distinct IDs for every turn, decision, roll, event, and outgoing message.

## Initial save template

Copy [campaign-template.json](../assets/campaign-template.json) into a new campaign directory. Replace all null values that are necessary to start. Set the status to ready only after validation.

Use [event-record-template.json](../assets/event-record-template.json) as a starting point for an event record. Give each die a unique draw ID and record its raw result.

Create the other files when you have their first valid records. Do not create fictional events just to fill a file.

## Commit procedure

Before a game turn, read the latest committed state and check for concurrent updates.

1. Acquire an exclusive campaign lock with a finite expiry.
2. Save each outgoing decision ID before sending it.
3. Save the player message ID or visible delivery evidence.
4. Save the received declaration before applying it.
5. Save the dice results before you use them.
6. Apply the event once.
7. Update all affected state records.
8. Commit the complete state and the outgoing result as one checkpoint.
9. Verify that the checkpoint is present in the remote private repository.
10. Deliver the recorded result.
11. Record the delivery status and commit it.
12. Release the lock.

Use a compare-and-update operation or an equivalent exclusive lock. Do not overwrite a newer checkpoint. Stop if the storage system cannot ensure that one agent owns the turn.

Do not mark an event as resolved before the state update is complete. Do not retry a send if its previous delivery is uncertain. Inspect the actual player chat first.

## Condensed campaign save

Keep a human-readable save in `public/summary.md` in addition to the full event log. Update it after each committed turn and when the director requests a save.

1. Read the preceding summary and all events after its last event ID.
2. Merge the new facts with the preceding summary.
3. Keep only events with a significant effect on the plot or a long-term or permanent character-state change.
4. Record the exact current character state and each change since the preceding summary.
5. Record active quests and their remaining objectives.
6. Check the summary against the authoritative character and event records.
7. Save the summary and its last event ID in the same checkpoint.

Do not discard the full event log. A summary does not replace the rules-related state or unresolved action record. Do not include hidden DM facts in a player-facing summary.

Use the campaign language and this format:

- Day: [in-game day]
- For each character: [name]
  - HP: [current]/[maximum]
  - Location: [location]
  - XP: [previous] to [current]; level change: [yes/no]; level: [level]
  - Class resources and spell slots: [current/maximum by resource]
  - Current conditions and their durations: [effects]
  - Items and currency obtained: [quantities]
  - Items and currency lost: [quantities]
- Significant event history: [event descriptions in chronological order]
- Current quests:
  - [quest name]
  - Type: [main / side / other]
  - [required / optional] [objective and status]

Omit fields that do not apply. Do not omit a field only because its value is zero. Record the complete current inventory in the character sheet even when the summary shows only changes. On a resume, use the summary for continuity and the authoritative records for rule resolution.

Apply the SRD attribution in [NOTICE.md](../NOTICE.md) to any distributed save that includes SRD material.

## Resume

1. Confirm the director's authorization and the current campaign status.
2. Read the latest valid save.
3. Check the schema version and rule edition.
4. Inspect the event history for an incomplete event.
5. Check each recorded delivery against the actual player chat.
6. Resume the first incomplete operation with its existing ID.
7. Use the recorded dice results if the roll is complete.
8. Complete the interrupted checkpoint before a new turn.
9. Resume the authorized schedule.

If a conversation becomes too long, save a character-specific recap. Make a continuation chat only if necessary. Give it the selected SRD, validated sheet, known facts, and current decision. Do not copy DM secrets. Update the recorded channel ID.

Estimate context usage if the service does not show it. Use a conservative limit and save at every turn. Never assume a specific model context window.

If the private repository is not available, pause play. Do not produce a new event that you cannot save.
