# The Roadmap: Which Skill Do I Need Right Now?

One page, whole system. Find your situation, invoke the skill. If nothing here matches, run `/cold-email-kickoff` and let it figure out where you are.

## The first-campaign path

The linear road through all six tracks. Strategy first, always: the offer decides whether the campaign works, and everything downstream just executes it.

```
/cold-email-kickoff                      <- start here, always
    |
    v
TRACK 1: STRATEGY & OFFERS
/icp-builder                             <- writes profiles/profile.yaml
/offer-framing                           <- what the emails actually offer
/lead-magnet-builder                     <- only if the frame needs a free asset
/offer-testing-roadmap                   <- week-by-week angle plan
    |
    v
TRACK 4: INFRASTRUCTURE (skip if you have warmed inboxes)
/domain-inbox-setup                      <- domains + inboxes, 2-3 week warmup
    |                                       (build the list and copy DURING warmup)
    v
TRACK 3: LIST BUILDING
/ai-ark-list-builder                     <- targeting -> preview -> export
/email-verification                      <- ONLY for lists you brought from elsewhere
/list-hygiene                            <- dedup, exclusions, the MX check
    |
    v
TRACK 2: COPYWRITING
/cold-email-copywriting                  <- variants in house style
/sequence-architecture                   <- the 4-step structure and timing
/spintax-depth                           <- send-level variation
    |
    v
TRACK 5: SENDING
/emailbison-campaign-launch              <- assembles everything, DRAFT only
/pre-launch-qa                           <- the gate. No checklist, no launch.
    |
    v
YOU press start
    |
    v
TRACK 6: REPLY HANDLING
/reply-classification -> /reply-drafting -> /reply-followups
    |
    v
/sender-scaling                          <- scale on proven replies, then loop back
                                            to the next angle on your roadmap
```

## Situation to skill

| You're saying | Invoke |
|---|---|
| "Where do I start?" / "I'm new to this" | `/cold-email-kickoff` |
| "I want to learn every piece properly first" | `/cold-email-starter-kit` |
| "I don't know who to target" | `/icp-builder` |
| "No one is replying" / "my cold email isn't working" | `/offer-framing` |
| "I have nothing to give away" / "my CTA feels weak" | `/lead-magnet-builder` |
| "My offer flopped, what do I test next?" | `/offer-testing-roadmap` |
| "Write my copy" / "give me variants" | `/cold-email-copywriting` |
| "How many follow-ups? When does step 2 go out?" | `/sequence-architecture` |
| "Every send looks identical" / "spin this email" | `/spintax-depth` |
| "I need domains and inboxes" / "I need senders" | `/domain-inbox-setup` |
| "Build me a lead list" / "I need more leads" | `/ai-ark-list-builder` |
| "My AI Ark search returns junk or nothing" | `/ai-ark-api` (reference, backs the builder) |
| "Is my list any good?" / "I bought a list, is it safe?" | `/email-verification` |
| "Clean this list" / "don't email our customers" | `/list-hygiene` |
| "My emails are bouncing" / "we're landing in spam" | `/deliverability-triage` |
| "Set up the campaign" / "upload the leads" | `/emailbison-campaign-launch` |
| "How does the EmailBison API handle X?" | `/emailbison-api` (reference) |
| "Is this ready to send?" / "let's go live" | `/pre-launch-qa` |
| "I want more volume" / "can I send 50 per inbox?" | `/sender-scaling` |
| "A reply came in, is it good?" / "count my interested replies" | `/reply-classification` |
| "They replied, now what?" / "how do I answer this objection?" | `/reply-drafting` |
| "They were interested, then went quiet" | `/reply-followups` |

## The first-campaign sequence, in order

1. `/cold-email-kickoff`: four questions, then it routes you.
2. `/icp-builder`: define who you're emailing. Writes `profiles/profile.yaml`.
3. `/offer-framing`: decide what you're offering. Add `/lead-magnet-builder` if the frame needs a free asset.
4. `/offer-testing-roadmap`: plan the first 4 angles, one per week.
5. `/domain-inbox-setup`: buy domains, create inboxes, start warmup. Skip if you already have warmed senders. Steps 6 to 9 happen during the warmup window.
6. `/ai-ark-list-builder`: build the list from your profile. (Bringing your own list instead? `/email-verification` first.)
7. `/list-hygiene`: dedup, exclusions, MX check. Every list, every source.
8. `/cold-email-copywriting`: write the variants for the week 1 angle.
9. `/sequence-architecture`, then `/spintax-depth`: structure the 4 steps, add send-level variation.
10. `/emailbison-campaign-launch`: assemble the campaign. It lands as a draft, always.
11. `/pre-launch-qa`: run the gate. Everything passes, YOU press start.

Then replies start landing and Track 6 takes over: `/reply-classification` to judge them, `/reply-drafting` to answer them, `/reply-followups` when an interested prospect goes quiet. When a variant proves itself (interested replies at 10%+ of replies is good, 20%+ is great, under 5% is bad), `/sender-scaling` tells you how to grow volume without torching your domains.

## Troubleshooting: what's actually broken?

Work down this tree in order. Most people jump to the copy; the copy is almost never the first problem.

**Nobody replies at all**
- Under ~200 sends: too early. Wait.
- Real volume out, near-zero replies: rule out delivery first with `/deliverability-triage`. If delivery is clean, the problem is the offer. Run `/offer-framing`, then pick the next angle with `/offer-testing-roadmap`. Volume is fuel, not the fix.

**Replies come in, but they're hostile or "not a fit"**
- Delivery and copy are working; the targeting isn't. You're reaching the wrong people. Run `/reply-classification` to see the real breakdown, then fix the list: `/icp-builder` to sharpen the profile, `/ai-ark-list-builder` to rebuild against it.

**Interested replies, but no meetings**
- The leak is after the reply. Check your answers against `/reply-drafting` (deliver the promise, never gatekeep behind a call), and chase quiet prospects with `/reply-followups`.

**Bounces are high**
- `/deliverability-triage`, and nothing else until it finishes. It diagnoses by ESP and SMTP code before touching anything. Do not reflex re-verify the list; that's the expensive wrong move it exists to prevent. Threshold: act on sustained 6%+ across 2+ days, ignore one-day spikes.

**Can't send at all / senders disconnecting / no inboxes**
- Infrastructure. `/domain-inbox-setup` if you're missing domains or inboxes, `/deliverability-triage` if senders you had are dropping. And if inboxes are just young: wait out the warmup. There is no skill that replaces time.

**Everything is set up but you're scared to press start**
- Good instinct. `/pre-launch-qa`. That's exactly what it's for.
