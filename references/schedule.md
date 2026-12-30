# Schedule and reports

## Schedule

Use the host agent's durable scheduling function, not an in-chat promise. Create one schedule per active campaign.

The default game turn interval is 30 minutes. The default director report interval is 3 hours. Use the director's time zone for report times.

Wait for the director's approval before you enable the first schedule. Record the schedule ID and next run in the private save.

At each scheduled wake:

1. Check that the campaign is active and the schedule is authorized.
2. Read the latest checkpoint.
3. Apply new authorized director instructions.
4. Check permitted model usage and remaining budget.
5. Check the player channels and random source.
6. Run one complete game turn.
7. Save and verify the checkpoint.
8. Send a report if a report is due or a major event occurred.

Do not start a second run if the first run is active. Do not generate additional turns to make up for a missed wake. Continue from the first incomplete event at the next available wake.

Do not assume scheduled wakes occur at exact times. The host can delay execution. Record the actual timestamp.

## Failure and timeout

Use the host's supported wait mechanism. Set a finite response timeout that fits the run. The default is 5 minutes when the host can support it.

If a player does not respond, inspect its chat. Record the pending decision. Do not choose an action for that player unless the director approved a specific substitution rule.

If one player's decision affects all players, pause that scene until the decision arrives. Other independent scenes can continue if the rules permit them.

When a service is unavailable, the account expires, or the model reaches its limit, stop the affected action. Do not use a paid model, new account, or bypass procedure without approval.

Notify the director once when a blocker requires action. Do not send repeated unchanged error reports. Resume after an authorized service is available, or pause until the director acts.

## World report

Send an immediate report for a major event:

- A major plot change
- A character death, level change, or permanent consequence
- A significant change to the world
- A decision that needs the director
- A blocking service failure
- The end of the campaign

Also send a report every 3 hours if the game made progress. Include the time range, campaign chapter, player actions, dice outcomes of importance, world changes, and current state.

Use the director's language. Give a useful narrative, not the full raw conversation. Include significant private facts only in the director's verified private channel. Send player-facing summaries separately.

State which actions are still pending. Give the director enough information to choose an NPC cameo or legal world change. Do not reveal director involvement to the players.

## Pause, resume, and stop

Pause at the next safe checkpoint if the director requests a pause. Stop new player messages immediately. If a response is already in progress, save its status without applying new effects.

Disable the schedule during a director-requested pause. Preserve the state and the pending decision.

On a resume request, follow the resume procedure. Enable only the authorized schedule.

At the campaign ending, save the final state and disable its schedule. Send the final report. Do not start new campaigns or other remote sessions without authorization.
