# AI Text Message Appointment Scheduler: How One Booking Runs End to End, What the No-Show Data Shows, and Which CloseBot Plan Fits

An AI text message appointment scheduler replies to a new lead in seconds, reads your live calendar, offers real open slots inside the text thread, and writes the confirmed booking back to your calendar and CRM without anyone touching it. What happens after the booking matters just as much. In a randomized study of 54,066 patients, two automated reminders pulled no-shows down to **4.4%**; a single reminder sent three days ahead left the rate at **5.8%**.

Below: the full booking loop step by step, the no-show numbers worth budgeting against, the TCPA and 10DLC rules that decide whether your texts get delivered at all, what building this yourself really costs, how the main tools compare on published capability, and CloseBot's four plans with current prices.

> **Short answer for most readers:** CloseBot Business at **$97/month**, or **$970/year** (roughly $81/month), covers up to 100,000 AI replies with unlimited seats and no per-message fee. If you're still testing whether SMS booking works for your offer, stay on Free (100 AI replies a month) until you hit the ceiling. Agencies white-labeling for clients need Agency at **$397/month** plus $0.012 per message.
>
> 👉 [See CloseBot's current plans and start the 7-day trial](https://closebot.com/plans?fpr=li87)

## CloseBot plans and prices

| Plan | Core limits and features | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Free | 100 AI replies/month, 1 seat, unlimited AI agents | $0 | Free, no expiry stated | [Start on Free](https://app.closebot.com/a?fpr=li87) |
| Business | Up to 100,000 AI replies, unlimited seats, unlimited training uploads, no per-message fee | $97/mo, or $970/yr (≈$81/mo) | Monthly or yearly | [Open Business](https://closebot.com/plans?fpr=li87) |
| Agency | White-label client portal, cost re-billing, $0.012 per message | $397/mo | Monthly | [Open Agency](https://closebot.com/plans?fpr=li87) |
| Growth | HIPAA, quarterly audits, priority uptime and support | Custom quote | Quoted | [Request Growth pricing](https://closebot.com/plans?fpr=li87) |

CloseBot's own pages don't agree on the entry price. A September 2026 company post lists Business at $97/month; the plans page shows $81/month when you pay $970 for a year. Budget $97 unless you're ready to pay upfront. A third-party review published in November 2026 also notes there are no refunds, which makes the 7-day trial on paid plans the only safety net you get.

The yearly discount is real but small: $970 against $1,164 in monthly payments saves $194 over twelve months. On Agency, the message fee is the number that moves. At 20,000 outbound messages a month you're paying $240 on top of the $397; at 100,000 you're at $1,200. That fee exists because Agency is built for resale, and CloseBot expects you to bill it back to clients at your own markup.

## From the first text to a customer who shows up

A working scheduler runs the same six steps every time.

1. **A trigger fires.** A form fill, a missed call, or a CRM event sends the first text within seconds.
2. **The agent checks live availability** through a calendar integration such as Calendly, Cal.com, or Google Calendar.
3. **Specific slots go out in the thread**, and the agent handles "mornings don't work" or "anything after 5" without handing off.
4. **The customer confirms**, and the booking is written to the calendar and the CRM automatically.
5. **A reminder cadence runs** ahead of the slot.
6. **Reschedule and cancel get handled in the same thread**, so the appointment moves instead of dying.

Plura, which publishes the most detailed version of this loop, claims text-to-book responses in under 5 seconds against what it calls a 47+ hour industry standard. The 47-hour figure isn't sourced, so treat both numbers as vendor claims rather than benchmarks.

The details that separate a working setup from a demo show up in steps 5 and 6. Meera checks availability across up to 100 reps and can book round-robin, sends reminders to both the lead and the rep, lets the lead reschedule by replying to a text with no link to click, and sets reminder timing per campaign. Aktify's Scheduler AI puts the rep's direct number inside the reminder so last-minute changes skip the front desk entirely. Those three behaviors, two-way reminders, in-thread rescheduling, and automatic follow-up on no-shows, do more for your show rate than any amount of clever copy in the first message.

## How much can no-shows actually drop?

The 4.4% versus 5.8% gap comes from a randomized study of 54,066 patients cited in Plura's guide to AI SMS scheduling: two automated reminders beat one reminder sent three days out. A separate Penn Medicine trial from the Center for Health Care Transformation and Innovation, published in NEJM Catalyst on May 20, 2026 and covering 59,994 high-risk patients, found that layering an interactive voice call on top of SMS reminders cut no-shows by another **1.7 percentage points** and raised appointment completion by **1.9 points**. Both figures come from a vendor's write-up of third-party research rather than from the original papers, so read them as directionally solid rather than exact.

Put a dollar figure on it. If you book 600 appointments a month and your average appointment is worth $200, moving from 5.8% to 4.4% no-shows recovers about 8 appointments, or roughly $1,600. That math assumes your baseline resembles the study population, which it may not. The point is that the reminder cadence, not the conversational polish, is where the money sits.

Speed gets the booking in the first place. Plura cites eztexting data showing 87% of consumers read a text within 15 minutes, which is why the first message firing in seconds rather than hours changes the outcome.

## Compliance decides whether your texts arrive at all

This is the section most buying guides skip, and it's the one that can cost you more than the software.

**TCPA.** The Telephone Consumer Protection Act covers automated texts sent without consent. Statutory damages run **$500 per message**, up to **$1,500 per message** for willful violations, and class actions have no statutory cap. A single badly sourced list can produce a claim worth more than a year of revenue.

**10DLC.** US local numbers sending application-to-person traffic must be registered through The Campaign Registry, with both a brand and a campaign. Unregistered traffic gets filtered or silently dropped, and you often find out weeks later from a delivery report. Registering is a separate obligation from getting consent; doing one doesn't satisfy the other.

**Quiet hours.** Marketing texts go out between 8 a.m. and 9 p.m. in the recipient's local time under 47 C.F.R. § 64.1200(c)(1). Florida and Maryland cut off at 8 p.m. A scheduler that stamps everything with your office timezone will eventually text someone at 6 a.m.

A production-grade system needs three layers: carrier (FCC-licensed, STIR/SHAKEN authentication, branded caller ID), compliance (real-time DNC scrubbing, 10DLC registration, timestamped and immutable consent records, quiet hours enforced per recipient timezone), and memory (context that survives a switch from text to voice). Foundation-model APIs provide none of this. Most AI SMS tools are wrappers on a third-party communications platform, which means compliance checks happen after the message has already left your account, if they happen at all.

One question sorts vendors quickly: does the compliance check run before the message is handed to the carrier, or is it a dashboard you're supposed to watch?

## Build it yourself, or buy it?

There's a public reference build worth looking at if you're considering DIY: an MIT-licensed sample on GitHub using Azure Communication Services for real phone numbers, Azure OpenAI for language handling, Event Grid to deliver SMS webhooks, and a FastAPI backend on Python 3.12+.

It's a useful reality check. The demo calendar is 30 days long, weekdays only, 9-to-5, 30-minute slots, 80% pre-booked, and every appointment is a "consultation." Reminders are triggered by an inbound text because that keeps the demo self-contained; in production you'd need a scheduled job publishing a 24-hour pre-appointment event. The repo's own to-do list gives away the real scope: appointment confirmation, a connection to Outlook or Google Calendar, appointment types and durations, stored customer preferences, and timezone support for multiple locations. Billing is per message and per token, so costs scale with volume and you own the monitoring.

Buy unless you have engineers on staff and genuinely unusual scheduling logic. The calendar integration is a weekend of work; the consent records, 10DLC registration, DNC scrubbing, and per-timezone quiet hours are not.

## How the main tools compare on published capability

| Tool | Channels | Scheduling capability (as published) | Integrations | Published price |
| --- | --- | --- | --- | --- |
| Meera | SMS, voice, email | Instant text to new leads, availability across up to 100 reps, round-robin booking, reminders to lead and rep, no-show detection with text rebooking, 90+ languages | 700+ apps via Zapier; native integrations listed as "coming" | Not published |
| Aktify Scheduler AI | SMS | 100+ bookings/day and 25–30% booking rate (vendor claims), real-time multi-calendar availability, reminders carry the rep's direct number, multi-territory routing | GoHighLevel, HubSpot | Not published |
| Aseto | WhatsApp, Instagram, Telegram, Facebook, website | Four separate agents for booking, reminders, rebooking, and FAQ | Not detailed on the page reviewed | Not published |
| Plura | SMS, voice, RCS | Six-step booking loop on its own FCC-licensed carrier, cross-channel memory, DNC scrubbing and quiet hours enforced before send | HubSpot, Salesforce, Calendly, Cal.com, Google Calendar (50+ tools claimed) | Not published |

None of these four publishes pricing, so a cost comparison isn't possible from public pages. Compare them on capability and then get quotes.

## Where CloseBot fits, and where it doesn't

CloseBot is an AI appointment setter for inbound leads. It answers new leads by text, qualifies them, follows up with the ones who don't book, and puts calls on the calendar. Native integrations cover HubSpot and HighLevel, which tells you most of what you need to know about the intended buyer: agencies and HighLevel resellers running lead-gen for clients. The company says more than 1,000 agencies use it and that it has booked over 1 million appointments across industries, both company claims with no independent verification.

The agency features are the reason to pick it over a generic bot. Agency plans get a white-label client portal and the ability to re-bill message costs at your own markup, with the platform charging you $0.012 per message. CloseBot also refuses "bring your own key" setups on security grounds, so your model access is bundled rather than something you manage.

Three things to weigh before you commit:

**The pricing pages disagree with each other**, as covered above. Ask which number applies to your account before you pay.

**There are no refunds.** The 7-day trial on paid plans is your entire evaluation window, so use it on real traffic, not a demo number.

**Compliance details aren't documented on the pages reviewed.** 10DLC brand and campaign registration, per-recipient-timezone quiet hours, and consent record retention are the three things that decide whether US texting works at scale, and CloseBot's public material doesn't spell them out. If you're sending volume to US mobiles, get written answers from support before you migrate a client onto it.

Where CloseBot is the wrong pick: you need voice or RCS in the same workflow, you're running cold outbound rather than answering inbound replies, or you send fewer than 100 AI replies a month and should simply stay on Free.

If you're weighing Business against Agency, 👉 [compare both plans side by side](https://closebot.com/plans?fpr=li87) and check whether the white-label portal is worth $300 a month plus message fees to you.

## FAQ

**Do I need consent before the first automated text?**
Yes, for automated texts to US mobiles under TCPA. Keep timestamped records of how and when each contact opted in, and register your 10DLC brand and campaign separately. Consent and registration are two different obligations and you need both.

**Is an AI scheduler worth it if I only book 20 appointments a day?**
Run the arithmetic on your own numbers. At 600 bookings a month and a $200 average appointment, closing the 5.8%-to-4.4% gap recovers about $1,600 a month. Below roughly 100 replies a month, a free tier covers you and the AI is a convenience rather than a revenue lever.

**Can it handle vague requests like "next Tuesday afternoon"?**
A scheduler reading a live calendar can. The Azure reference build handles "next week" and "Monday afternoon" and returns specific slots. What it can't do is invent availability, so the calendar integration has to be real before anything else works.

**Will switching tools lose my existing appointments?**
Bookings live in your calendar and CRM, so a new scheduler reads them rather than owning them. The things that don't transfer cleanly are consent records and message history. Export both before you cancel anything.

**What does CloseBot cost once I'm past 100,000 replies?**
Business includes up to 100,000 AI replies with no per-message fee; past that, overage protection is wallet-based. On Agency, every message costs $0.012 regardless of volume, which you're expected to re-bill.

## Which plan to pick

- **Testing the idea, under 100 replies a month** → Free. Nothing to decide.
- **One business, real lead flow** → Business. $970 upfront for the year beats $1,164 in monthly payments, and 100,000 replies covers most single-location operations.
- **Agency with two or more clients** → Agency at $397/month. Do the message math first: 20,000 messages a month adds $240, and the white-label portal only pays for itself if you're charging clients for access.
- **Healthcare or anyone facing audits** → Growth, on a custom quote.

Two things to confirm before you pay: who submits the 10DLC brand and campaign registration and who covers the registry fees, and whether reminder timing can be set per campaign or client rather than globally. Both are easy to promise in a demo and painful to discover missing in month two.

👉 [Start with CloseBot's Free plan, or open Business and Agency pricing](https://app.closebot.com/a?fpr=li87)
