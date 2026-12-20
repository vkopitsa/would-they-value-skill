# Example: how valuable is a shared family calendar app, and to whom?

> Simulated estimate made with LLM personas and Semantic Similarity Rating (SSR). Use it to compare groups and ideas, not as a measurement.

This is a real run of the skill, summarised.

## 1. Summary
- **Thing:** "FamilyHub", a shared calendar app for a household. Everyone sees one calendar; it reads school, work and doctor emails and adds the events, sends each reminder to the right person, keeps a shared shopping list, and has a one-tap "arrived safely" check-in.
- **Groups:** new parents, students, retirees. 3 personas per group, varied in need strength and skepticism.
- **Measured:** value (1 answer per persona) and benefit importance for 4 features (Features mode). Price not shown.
- **Headline:** new parents value it most (3.06), then students (2.85), then retirees (2.53). All three ranges overlap, so this is a **lean**, not a clear gap. Each group values a **different feature**, and in every group the value comes from the persona with the strongest need.
- **Main barrier:** privacy. 8 of 9 personas did not want an app reading their email or sharing their location.

## 2. Value by group
| Group | n | Mean (range) | Value index | High value (4–5) | Low value (1–2) | Reading |
|---|---|---|---|---|---|---|
| New parents | 3 | 3.06 (1.74–4.38) | 52 | 35% | 34% | Moderate |
| Students | 3 | 2.85 (1.87–3.83) | 46 | 26% | 36% | Low |
| Retirees | 3 | 2.53 (1.63–3.43) | 38 | 16% | 50% | Low |

```
New parents  ██████████░░░░░░░░░░  52
Students     █████████░░░░░░░░░░░  46
Retirees     ████████░░░░░░░░░░░░  38
```

Inside each group, need strength drives the score more than group membership:

| Group | High need | Medium need | Low need |
|---|---|---|---|
| New parents | Ana, 2 kids, partner on shifts: **4.08** | Mark, Google Calendar works: 2.79 | Lisa, one baby, home most days: 2.31 |
| Students | Priya, café shifts + roommates: **3.31** | Kevin, lives with family, car juggling: 3.16 | Tom, 3 roommates, group chat: 2.07 |
| Retirees | Maria, lives alone, kids worry: **3.22** | Ruth, picks up grandkids: 2.35 | George, few appointments: 2.02 |

No group splits into two camps (that needs at least 2 personas at ≥ 3.5 and 2 at ≤ 2.0).

## 3. Benefit ranking by group
| Feature | New parents | Students | Retirees | All |
|---|---|---|---|---|
| Reminders to the right person | 3.03 | **3.12** | 2.90 | **3.02** |
| Events added from emails | **3.48** | 2.34 | 2.13 | 2.65 |
| Shared shopping list | 2.80 | 3.01 | 2.14 | 2.65 |
| "Arrived safely" check-in | 1.95 | 2.24 | **2.99** | 2.40 |

- **New parents:** reading emails into the calendar is the top benefit. It fixes their real problem: notices from school and the pediatrician that never reach the calendar.
- **Students:** reminders and the shared list, for roommates, chores and shifts. Reading email matters only to the student whose inbox is full of shift and interview emails.
- **Retirees:** the check-in matters most, carried by Maria (4.25), whose children call every time she gets home. Ruth's top feature is the reminders for grandkid pickups (4.25).
- The check-in is last overall, but first for retirees. A feature that looks weak in a total can be the main reason for one group.
- No feature scores ≤ 2.0 for every group, so none is a clear candidate to drop.

**Consistency check:** each persona's top feature matched what they had named as valuable in their separate value answer (9 of 9).

## 4. Why, per group
**New parents**
- Drives value: missed school and doctor emails; nobody clearly owning each pickup.
- Limits value: an existing shared calendar that mostly works (fundamental); a partner who might not use it (fixable through onboarding).
- "Stuff falls through the cracks every week … the paper calendar on the fridge just can't keep up." (Ana)

**Students**
- Drives value: roommate groceries and chores; shift changes.
- Limits value: it sounds "built for families" (fixable: position it for any shared household); group chats already do the job (fundamental).
- "Groceries are a mess of group texts and 'who bought the oat milk?'" (Priya)

**Retirees**
- Drives value: reassurance for worried children; grandkid pickup days.
- Limits value: a paper planner or wall calendar that works (fundamental); fear of being tracked "like a parcel" (fixable: share location only on tap).
- "One tap would ease their minds and mine." (Maria)

## 5. Fixable vs fundamental barriers
| Fixable | Fundamental |
|---|---|
| Let users choose which senders the app may read (school, doctor), not the whole inbox | An existing calendar or paper system already works |
| Share location only when the user taps, never all the time | Small households with little to coordinate |
| Market it for any shared household, not only families | |
| Send reminders as plain text messages, with little setup | |
| Help get the second adult in the household to use it | |

## 6. Personas
| ID | Group | Who | Need | Skepticism |
|---|---|---|---|---|
| G1-P01 | New parents | Ana, 34, nurse, Denver suburb, $90k, kids 2 and 5 | high | low |
| G1-P02 | New parents | Mark, 39, accountant, Raleigh, $120k, son 7 | medium | medium |
| G1-P03 | New parents | Lisa, 31, teacher on leave, rural Ohio, $55k, baby | low | high |
| G2-P01 | Students | Tom, 20, Boston, $10k, 3 roommates | low | medium |
| G2-P02 | Students | Priya, 22, Austin, $18k, café job, roommates | high | low |
| G2-P03 | Students | Kevin, 19, Phoenix, $8k, lives with family | medium | high |
| G3-P01 | Retirees | Ruth, 72, Tampa, $40k, picks up grandkids | medium | medium |
| G3-P02 | Retirees | George, 68, Minneapolis, $75k, lives with wife | low | high |
| G3-P03 | Retirees | Maria, 75, Sacramento, $32k, lives alone | high | low |

## 7. When not to trust these results
Only 3 personas per group and 1 value answer each, so every group range is wide and the group order is a lean. Privacy attitudes vary a lot between real people. Personas spread more than real people do.

## 8. Next steps
- Interview 5 high-need parents about the email feature, and test the "choose senders" fix.
- Test a "household" version of the message with students.
- Test the check-in as a separate product for adult children of older parents living alone.
