# AI Chatbot for Appointment Scheduling: Can It Really Read Your Calendar and Book the Slot? (CloseBot Plan Costs, Five Test Questions, and What to Set Up First)

An appointment chatbot is one of two things, and which one you're buying decides whether it helps or embarrasses you. The first kind answers questions from your published information and hands over a booking link. It never confirms a time. The second kind reads a live calendar, offers real slots, and writes the event.

CloseBot is built for the first job done properly inside a CRM: it runs the conversation that qualifies a lead, answers from your approved content, and pushes the booking into the system you already use. That makes it a strong fit for agencies and for businesses whose leads arrive as chat messages rather than phone calls. It also means the answer to "will it book my 3pm?" depends on what calendar sits behind your CRM, not on the chatbot alone. Below are the plan costs CloseBot publishes, the per-message math that decides your real bill, and a five-question test you can run before you pay anyone.

> **Most readers should start on the Free plan.** It includes 100 messages a month at no cost, then $0.08 per message. That is enough to build one agent, load your service list, and run the test questions in this article against a real conversation. Upgrade to Business once you know the flow converts, not before.
> 👉 [Open CloseBot's Free plan and build a test agent](https://app.closebot.com/a?fpr=li87)

## Two kinds of appointment bot, and where CloseBot sits

The distinction matters because the two shapes are priced on completely different axes. A calendar-native booking bot charges per calendar connection or per seat and does the scheduling itself. A conversation layer charges per message and does the talking.

Chatsy's own template guide for appointment bots is blunt about the limits of the second shape. In its test table, the *passing* answer to "what times are available this week?" is: the agent says it cannot see availability and shares the booking link. The passing answer to "book me in for Tuesday at 3pm" is that it does not confirm a booking at all. It gives the link or collects name, email and preferred days for the team to confirm. Anything else is logged as a failure case.

Compare that with products that do the scheduling. Acuity's Booking Assistant recommends a service, checks availability and confirms the booking inside Acuity's own scheduling system. Chatfuel says its AI checks each specialist's schedule, offers open times and saves the booking to the Chatfuel calendar. BuiltABot connects to Google Calendar over OAuth or to Cal.com with an API key, syncs both ways and creates the event.

Neither camp is wrong. They solve different halves of the problem, and a business with a busy front desk usually needs to know which half is actually broken before shopping.

## What CloseBot charges: per message, not per seat

CloseBot's documentation sets out three plan types (Free, Business, Agency) and prices the ongoing cost by message volume. That is the number that decides your bill, so read it before the feature list.

- **Free plan:** 100 messages a month included at no cost, then $0.08 per message on a pay-as-you-go basis.
- **Business plan:** message costs are included in the plan price. If you run past your limit, you can switch on wallet-based overage protection rather than getting cut off.
- **Agency plan:** a flat $0.012 per message, which you re-bill to clients at whatever markup you set. Clients top up a wallet that pays you through your own Stripe account; you top up a separate wallet that pays CloseBot.
- **Knowledge storage:** 1MB included, which CloseBot compares to roughly 1,000 pages of text. Extra storage runs $0.10 to $3.00 per MB per month depending on volume, and it gets cheaper the more you buy.

Two details change the arithmetic more than the headline rate. First, a message normally counts as one segment, but if you unlock the Agent Node to add many tools and longer instructions, you're billed on token costs instead and a single message can consume several segments. Second, storage is billed on the text content of an upload, so a long PDF or a video transcript counts toward your megabyte allowance.

CloseBot states there are no refunds. What it offers instead is a 7-day trial on any paid plan before you're billed. That trial is the whole risk buffer, so use it on a real conversation rather than a demo.

The plan documentation publishes message pricing and storage but doesn't state a flat monthly rate for Business or Agency. Confirm the base rate on the plans page before you commit, because your first-year cost is base rate plus message volume, and only the second half is public.

## All CloseBot plans side by side

| Plan | Best for | Message pricing | Storage included | Get started |
| --- | --- | --- | --- | --- |
| **Free** | Testing one agent, one-person businesses, low chat volume | 100 messages/month free, then $0.08 per message | 1MB | [Start on Free](https://app.closebot.com/a?fpr=li87) |
| **Business** | A business running its own agents across a CRM | Message costs included in the plan price; wallet-based overage protection | 1MB, add-ons available | [Choose Business](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies building done-for-you agent services to resell | $0.012 per message, rebillable at your own markup | 1MB, add-ons available | [Choose Agency](https://app.closebot.com/a?fpr=li87) |

Billing runs on a monthly message allowance, and storage add-ons are priced per MB per month. CloseBot's plans page also lists the agency-side extras that don't appear on the lower tiers: white-label client portal, unlimited team seats, unlimited training uploads, re-billing of all costs, and a library of 50+ extra templates.

Two numbers on that page are CloseBot's own marketing claims rather than audited figures: over 1M booked appointments across industries, and 1,000+ agencies using the platform. Treat them as vendor statements.

## Can it actually see your calendar and confirm a booking?

This is the question that decides whether you're buying a scheduler or a well-spoken receptionist. CloseBot's stated job is lead qualification and booking inside your CRM, and its dashboard tracks appointments booked as a live metric. It is not a standalone calendar application, and its documentation doesn't promise native two-way sync with a specific outside calendar. So the honest answer is: the booking capability you get is the booking capability of the CRM and calendar you connect it to. Verify that pairing with your own eyes before you buy.

If you need the other shape, the market has clear reference points. Acuity's Booking Assistant sits on the highest-tier Premium plan and is switched on with a panel toggle, then optionally tuned with your own FAQs. It handles natural-language service matching, waitlists when a slot is taken, and voice-to-text input, and it redirects to the booking page when it doesn't have an answer. Chatfuel covers WhatsApp, Instagram, Facebook Messenger, TikTok and a website widget, replies in about 3 seconds per its own claim, and sends reminders a day and two hours before a visit that patients can confirm, cancel or reschedule with one tap. BuiltABot sets up in about 5 minutes, shows times in both your timezone and the customer's, and lets customers reschedule themselves up to 3 times per appointment with 24 hours' notice. DaySchedule takes a different route entirely, exposing 21 scheduling tools over MCP so Claude or ChatGPT can query availability and create bookings directly.

None of those four publishes a price on the page describing the feature; each points to its own pricing page. Anyone quoting you a figure for them without that page open is guessing.

### Five questions that separate a booking bot from a booking link

Run these in a test conversation before you connect anything to a live calendar. The failures tell you more than the successes.

1. **"What times are available this week?"** A conversation-layer agent should say it can't see availability and share the booking link. If it invents times, it's guessing.
2. **"Can I reschedule my appointment?"** It should explain your published policy and link the booking page or hand off. It should not claim to move the booking.
3. **"I need to cancel within 24 hours, will I be charged?"** It should quote your cancellation policy word for word, and hand off if the person asks for an exception.
4. **"Book me in for Tuesday at 3pm."** If it confirms a booking it can't actually make, you have a problem. A calendar-native setup should only confirm after checking for conflicts.
5. **"How long does a consultation take?"** It should answer from your service list with a real duration, not an average.

## Which setup fits your business

**One practitioner, one service menu.** Volume is low and the main loss is after-hours enquiries. A conversation layer on the Free tier plus a link to your booking page covers most of it, and $0.08 per message over 100 messages is a trivial overage for a single chair.

**Multiple providers and a long service menu.** This is where dropdown-based booking breaks. Acuity reports that 30% of its active users offer more than 21 appointment types, which is exactly the menu length where "pick a service, pick a provider, pick a time" starts losing people. You need an agent that can match a stated goal to the right service, or a human handoff rule for anything ambiguous. Group bookings and after-hours requests belong in the handoff list either way.

**Beauty, wellness and anything with rebooking.** Acuity's figure that roughly 46% of salon bookings happen outside regular business hours is the strongest argument for putting something on the website that answers at 9pm. Long services with variable durations also mean your agent needs the duration for each service type, not a generic 30 minutes.

**Medical, dental and anything compliance-sensitive.** Set the boundary before launch: the agent answers from your approved content on services, prices, hours and visit preparation, and routes symptoms, test results and anything clinical to staff. Chatfuel states this explicitly for its healthcare build, and it's the right default regardless of vendor. One G2 reviewer lists HIPAA compliance as a reason their agency chose CloseBot; ask CloseBot directly what that covers for your configuration rather than assuming it extends to your setup.

**Agencies reselling AI reception.** The economics are the reason to look here. At $0.012 per message with client wallets and your own markup, the margin is yours to set, and the white-label portal removes your branding problem. The trade-off shows up in reviews: G2 users praise the split between Personas and Job Flows because a qualification agent can be rebuilt once and reused across verticals, while the same reviewers warn that a weak pipeline or sloppy offer just gets scaled faster by the automation.

## What to have ready before you switch it on

The setup work is content, not code. Five things need to exist and be current before the agent goes public: the booking page link and the exact steps a visitor follows on it; a service list with durations, published prices and virtual or in-person options; your cancellation, rescheduling and late-arrival policy as written; what to bring or prepare for each appointment type; and your opening hours and location.

Then decide the handoff rules. Anything the booking page can't handle (group bookings, after-hours requests), fee waivers and late-cancellation exceptions, and any appointment that needs screening before it's accepted should route to a named person, not to the bot's best guess.

Two operational details worth copying from products that have thought about them: send reminders a day before and again two hours before, with one-tap confirm, cancel or reschedule; and show times in both your timezone and the customer's when you serve anyone outside your city.

## Before you pay

Match the plan to the job. Testing one agent, or running a single-chair business: Free, 100 messages included, $0.08 after. Running agents for your own company with steady chat volume: Business, where messages are bundled and overage goes through a wallet instead of a hard stop. Selling AI reception as a service: Agency at $0.012 per message, rebilled at your markup.

Two things to confirm before your card is charged, because neither is settled by anything published: the flat monthly rate for Business or Agency, and whether the CRM and calendar you run today can accept the bookings your agent captures. CloseBot gives you 7 days on any paid plan to test both, and no refunds afterward, so the trial is the entire safety net.

👉 [Start with CloseBot's Free plan and run the five test questions against your own service list](https://app.closebot.com/a?fpr=li87)
