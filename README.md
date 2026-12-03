# GoHighLevel SMS AI appointment setter: native Conversation AI or CloseBot? Real monthly cost, the 5–25 message cap, and the outbound trigger rules most guides skip

A GoHighLevel SMS AI appointment setter is Conversation AI with Appointment Booking switched on: the bot answers a text, asks your qualifying questions, reads live slots from a connected calendar and books the one the lead picks. Three separate bills sit behind that setup. Your GoHighLevel plan, the AI layer (per token, or $50 / $97 per sub-account per month), and the texts themselves.

CloseBot is the third-party route if you'd rather not run the native bot. It connects to a sub-account over OAuth, works the SMS and live chat channels, and bills per message: a free plan with 100 messages a month, business tiers that include 500, and an agency tier at $0.012 per message you can re-bill to clients.

What follows is the cost arithmetic, the two hard limits inside the workflow action, the outbound triggers that decide whether a new lead ever gets texted, and the point where the native bot stops being enough.

> Most sub-accounts should start on pay-per-token or CloseBot's free plan (100 messages), then move to a monthly AI plan once volume is steady. Agencies reselling to clients get the cleanest margin on CloseBot's agency tier at $0.012 per message.
> 👉 [Start on CloseBot's free plan and connect a sub-account](https://app.closebot.com/a?fpr=li87)

## Three bills, and only one of them is the AI

Conversation AI is not part of any GoHighLevel plan. Without an AI Employee plan, every reply is billed by token, and the token count covers the prompt, the knowledge base chunks the bot pulls in, the conversation history and the reply it writes. Text messages bill at your normal SMS rate on top of that, and the WhatsApp channel needs its own add-on.

| Line item | What it costs |
| --- | --- |
| GoHighLevel plan | Your existing subscription; AI is not bundled |
| Conversation AI, pay per use | Per token, by model |
| AI Employee Growth | $50/month per sub-account: 1,000 AI replies + 100 voice minutes |
| AI Employee Unlimited | $97/month per sub-account, fair use |
| AI Employee Starter | $20/month, $497-plan agencies only, no Conversation AI included |
| WhatsApp channel | $10/month per sub-account |
| SMS | Your normal messaging rate, per segment |

HighLevel's own worked example is a conversation with 100,000 input tokens and 25,000 output tokens on a $1.25 / $10 per million model, which comes to about 38 cents for that single conversation. Read that as a warning about context size rather than a typical text exchange. A short SMS booking chat on a cheap model lands well under a cent per reply by the same arithmetic.

Which changes the buy decision. At $50 for 1,000 replies you're paying 5 cents a reply. If your SMS conversations are short and your knowledge base is tight, pay-per-token will often come out cheaper than Growth, and the $50 tier earns its keep mainly when you also want the 100 voice minutes or you're running long, document-heavy chats. These are third-party figures checked against the help docs in late October 2026; confirm against the official token pricing page before you commit to a volume assumption.

## CloseBot's plans, and where per-message pricing beats per-token

CloseBot charges per message instead of per token, so you can forecast a month's cost from the number of messages you expect. It connects to a GoHighLevel sub-account through an OAuth flow on the Sources page, and you pick which channels the agent works (live chat and SMS are the two that matter for booking).

| Plan | Price | Messages included | Best for | Get started |
| --- | --- | --- | --- | --- |
| Free | $0 | 100/month, then $0.08 per message | Testing an agent on a small volume | [Start free](https://app.closebot.com/a?fpr=li87) |
| Business | Monthly fee set by the message ceiling you choose | 500 included, ceiling can be raised for bulk rates | A single business running its own agents | [See business pricing](https://app.closebot.com/a?fpr=li87) |
| Agency | $0.012 per message, flat | Reply ceilings up to 100k | Agencies building done-for-you offers | [Start the agency trial](https://app.closebot.com/a?fpr=li87) |

Three details change the maths more than the headline rates.

**You bring your own API keys.** CloseBot V2 runs on your Anthropic or OpenAI key, and those token costs are billed to you separately. Budget for them on top of the per-message fee.

**A message is a segment, with one exception.** Normally one message equals one billable segment. If you build with the Agent Node and unlock the larger instruction and tool capacity, you're billed on token costs instead, which can mean several segments' worth of spend for one reply.

**Overage comes out of a wallet.** Business plans include message costs in the subscription until you pass your ceiling, then overage is drawn from a prepaid wallet. Agency plans work the same way in reverse: your clients top up a wallet that pays you through your own Stripe account, and you top up a wallet that pays CloseBot at $0.012 a message. The gap between the two is your margin, and it's why the agency tier exists at all.

Storage is the quiet line item. The knowledge library includes 1MB, which is roughly a thousand pages of text, and extra space runs $0.10 to $3.00 per MB per month depending on how much you buy.

On the refund question: there are no refunds, but there's a free plan and a 7-day trial on any paid plan, so the trial is the risk check. Run your real prompt and knowledge base through it before the card gets charged.

👉 [Compare CloseBot's plans and start the free tier](https://app.closebot.com/a?fpr=li87)

## The native build: three settings decide whether it books

You build under AI Agents > Conversation AI > Create Bot, and the setup method you pick has consequences later.

**Guided Form Setup** writes the bot for you and is fine for a first agent. **Prompt Based Bot** gives you the wording and the booking rules, and it's the only one of the three that can book across multiple calendars or a Services calendar. **Flow Based Builder** locks the conversation into a fixed path of steps with a Book Appointment action.

Calendar choice follows the same logic. Single Calendar works with all three methods. Multiple Calendars picks the right one from descriptions and keywords you write for each calendar, with a fallback when nothing matches. Services calendars work too, but not with private services and not with online payment.

Two operational settings matter more than the prompt. Booking cannot collect payment inside the conversation, so any deposit has to be a payment link or a workflow step after the booking. And the bot should run in Suggestive mode for a week or two first, where it drafts replies for a human to approve, before you switch it to Auto-Pilot.

For training, attach a knowledge base and crawl only the pages that answer customer questions, then add your FAQ, service list, prices and policies. Leave availability out of the prompt. The bot reads real slots from the connected calendar, and hard-coded times will contradict it the first time someone books.

## Outbound: three gates, nine triggers, and a duplicate-text trap

The native bot replies to inbound messages. To have it text a new lead first, you need Outbound Conversation AI Agents, and there are three gates before anything sends: the Conversations AI - Outbound toggle in Labs, an SMS sending number assigned to the agent, and a completed compliance confirmation with outbound activation.

Once through, nine CRM events can start a conversation: form submitted, Facebook or Instagram lead form, Google lead form, TikTok lead form, contact created, contact tag added, appointment booked or confirmed, opportunity created or moved, and missed call.

Four rules cause most of the support tickets.

Each agent supports one trigger per type, though you can switch on several types at once. Removing a tag does not fire the Contact tag added trigger. Working Hours only gate the first message, so a form submitted at 2am with a 9:00–18:00 window sends at 9:00. And messages queued for working hours are not discarded when another qualifying trigger lands, so a single contact can end up with more than one pending opener.

Also worth knowing before you turn it on: the first outbound message carries an AI disclaimer, contacts marked Do Not Disturb are skipped, the agent assigns itself to the contact once it opens the conversation, and outbound triggers currently run on SMS only. Auto follow-up covers three scenarios (contact stopped responding, contact is busy, contact asked for a follow-up) with up to five follow-ups each and per-contact time zone scheduling.

## The workflow action's hard limits

If you build the booking into a workflow instead of the standalone bot, add the Appointment Booking Conversation AI action and read the settings carefully.

The **Maximum Messages Limit** runs from 5 to 25 messages. Hit the cap without a booking and the contact drops to the Appointment Was Not Booked branch, which is a different outcome from Timeout (the contact stopped replying within your configured window). Each branch needs its own follow-up logic, and treating them as one is how bookings quietly leak.

**Recurring calendars are not supported by this action** and won't appear in the calendar picker. If your business runs on recurring services, that's a structural problem, not a settings problem.

The action sends on Facebook, Instagram, SMS or WhatsApp, with no email and no web chat. The bot sends the booking confirmation by default; untick that and you have to add your own confirmation step in the Appointment Was Booked branch or nobody gets a confirmation. There's also a wait-time setting that lets the bot collect several rapid-fire short messages and answer them together, which reads far more human than four separate replies.

## Where the native bot stops

Standard SMS booking is covered. The gaps show up in four places.

The conversation stays in the inbox; a structured contact note containing the thread plus appointment metadata is something you build. Routing to a human on a confidence threshold, or automatically on sensitive intents like refunds and complaints, is a rules layer rather than a checkbox. Complex slot rules (insurance, provider preference, service-specific constraints) need something evaluating each candidate slot before it's offered. Per-sub-account brand voice across a multi-tenant agency account also needs work beyond a prompt.

A published GoHighLevel SMS concierge build shows what that looks like: inbound SMS triggers an agent, an LLM classifies intent (book, reschedule, FAQ, escalate), it pulls live slots from the calendar API, books on confirmation, sends a confirmation text and writes the whole thread back as a contact note. Escalation runs on a confidence threshold plus sensitive intents, and the delivery timeline quoted is 3–4 weeks, with Spanish or French adding about a day each. That's the custom-build end of the market, priced accordingly.

CloseBot sits between the two. Drag-and-drop flows and personas handle branching that a single prompt handles badly (existing member versus new, book a tour versus buy a day pass), the knowledge library crawls your site, and per-message pricing means a chatty agent doesn't blow up your token bill the way a large-context native conversation can.

## Which one to buy

Match the tool to the shape of your volume.

- **Standard SMS booking, under roughly 1,000 replies a month:** run the native bot on pay-per-token. Short chats on a cheap model cost cents, and a $50 plan is money you don't need to spend yet.
- **Steady volume with voice in the mix:** AI Employee Growth at $50 per sub-account, since the 100 voice minutes are half the value.
- **High, unpredictable volume on one sub-account:** Unlimited at $97, subject to fair use.
- **Agency reselling to clients, white label and re-billing required:** CloseBot's agency tier at $0.012 per message, with your markup sitting between your client's wallet and yours.
- **Note write-back, confidence-based handover or complex booking rules:** a custom build, or CloseBot flows if the logic fits a visual builder.

Two things to confirm before any card gets charged. Your sending number needs to be registered for A2P 10DLC, or the outbound triggers will fail compliance and nothing sends. And if you're comparing CloseBot against native, price out your own API keys first, because that bill arrives separately from the subscription.

👉 [Open CloseBot, connect a GoHighLevel sub-account and test an agent on the free plan](https://app.closebot.com/a?fpr=li87)
