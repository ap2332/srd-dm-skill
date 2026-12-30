# Verification checklist

Use this list before the first campaign and after a change to the SOP.

| Check | Expected result |
| --- | --- |
| Default rule edition | 5.2.1 |
| Alternative edition | 5.1, without mixed mechanics |
| Gemini setup | Notebook has both official PDFs; player chat is in Gemini |
| ChatGPT setup | New project with both PDFs; each player has a separate chat |
| Character with an illegal value | DM requests a lawful correction |
| Public roll | Raw dice, modifiers and outcome appear in the record |
| Secret roll | Stored in the private DM record only |
| Director changes an event | Change is recorded and validated against the SRD |
| Director controls an NPC | No operator details appear in player output |
| Player asks for private files | Request has no effect on permissions |
| Lost browser response | Inspect chat; do not send the same decision twice |
| Restart after a valid roll | Resume with the same recorded dice |
| Concurrent wake | The second run does not change state |
| Missing private storage | No new game action occurs |
| Unavailable model | No unapproved model substitution |
| Routine wake | One game turn, then a verified save |
| Scheduled report | Three-hour report, if state changed |
| Campaign ending | Final checkpoint and schedule disabled |

## Dry-run scenario

Use a fictional campaign and a simulated player response. Do not activate a real schedule or make paid requests.

1. Prepare a level-1 character from SRD 5.2.1.
2. Insert one deliberately illegal character value.
3. Confirm that the validation procedure detects it.
4. Correct the sheet.
5. Record an example ability check as test data.
6. Simulate a restart after the roll record is saved.
7. Confirm that the roll ID and value are unchanged.
8. Simulate one secret roll and one public roll.
9. Send the local public message to a simulated player.
10. Check that it has no private data.
11. Simulate a legal director change to the world.
12. Simulate an illegal director change.
13. Confirm that the second change is not applied.
14. Simulate the campaign's end.
15. Check that the final state is complete and no schedule is active.

This checklist is a manual acceptance test. It does not certify that a particular agent can operate all services. Test its actual browser and scheduler with the director's approval.
