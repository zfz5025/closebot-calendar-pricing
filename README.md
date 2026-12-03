# AI appointment booking bot: does CloseBot book into your calendar, what the free plan includes, and when per-message costs start to bite

CloseBot's entry point is a free plan with 100 messages a month, and every paid tier is metered by message volume rather than by seat. Booking happens through your CRM, with native HubSpot and HighLevel integrations named on the plans page, so the calendar holding the appointment is the one inside that CRM. Whether that arrangement suits your front desk depends on where your calendar actually lives.

What follows is the published plan line-up, what the message metering costs once you pass the allowance, the questions that separate a bot which books from a bot which only chats, and the limits this category tends to bury in the FAQ.

> **Short version:** start on Free, keep the bot under 100 messages a month while you tune it, and move to Business once it books regularly. Agencies building done-for-you offers want Agency at $0.012 per message, re-billable to clients at whatever markup you set, with white-label included and a 7-day trial. 👉 [Start on CloseBot's free plan](https://app.closebot.com/a?fpr=li87)

## All CloseBot plans side by side

| Plan | Built for | What you pay | Message handling | Get started |
| --- | --- | --- | --- | --- |
| **Free** | Testing the builder, one-person businesses, low volume | $0 | 100 messages/month included, then $0.08 per message as you go | [Open the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running their own agent in their own CRM | Subscription with usage included; no flat monthly figure printed on the plans page | No extra per-message charge inside your allowance; wallet-based overage protection if you exceed it | [See the Business plan](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies reselling done-for-you agents, white-label and re-billing | $0.012 per message, billed to you and re-billable to clients | Client wallets top up your Stripe account; your own wallet covers your base usage with CloseBot | [Start the Agency trial](https://app.closebot.com/a?fpr=li87) |

Two things sit outside that table and matter as much as the numbers. There are **no refunds**, and every paid plan gets a **7-day trial before you are billed**, so the trial is the only risk-free window you get. Message costs are included in the subscription price up to your limit; past it, overage runs through a wallet you top up rather than a surprise invoice.

Knowledge storage is separate. Each account includes 1MB of text in the library, roughly 1,000 pages, and extra space runs $0.10 to $3.00 per MB per month depending on how much you buy.

## Which calendar does an AI appointment booking bot actually read?

Most bots can show a time. Far fewer can tell you whether that time is still free, and the difference shows up in the product documentation rather than the sales page.

Duki puts the distinction plainly: with an availability-check action enabled, it requests open slots from your scheduling system "instead of treating published opening hours as availability." MagizAI takes the opposite route and says so. Its times come from the booking form you build inside MagizAI, and it does not read Google Calendar or Outlook, so any block you create elsewhere has to be closed inside MagizAI too. HeyKiko works a third way, subtracting busy blocks from your Google Calendar before it offers anything, then writing the confirmed booking back into that same calendar. It connects to Google only; Outlook, Calendly and Cal.com are not connected.

CloseBot sits in the CRM camp. Its agents qualify leads and book appointments in your CRM, and the plans page names HubSpot and HighLevel as native integrations. If your team already lives in HighLevel, the appointment appears where your staff already look, which is the main reason agencies build on it. If your calendar is a standalone Google Calendar with nothing else attached, ask three questions before you pay:

1. Does the bot query live availability, or does it read published hours and hope?
2. Which calendar is authoritative, and does a booking write back into it in both directions?
3. What happens when a slot gets taken between the offer and the customer's yes?

A vendor who cannot answer the first one in a sentence is selling a chat widget with a booking button attached.

## What a message costs once you leave the free allowance

The Free plan covers 100 messages a month. Past that, the published rate is $0.08 per message, so a bot handling 1,000 messages in a month would run about $72 in overage on Free. That arithmetic is the reason the paid tiers exist: at any real volume, the subscription is cheaper than paying per message.

Agency pricing works differently again, because you are the reseller. CloseBot bills you $0.012 per message, you set the markup, and your client's wallet pays your Stripe account while your own wallet covers your base usage. CloseBot's own marketing puts the spread at agencies charging anywhere from $100 a month to $10k+ from a single client, which is a vendor claim rather than an audited figure, though it explains why the Agency tier is built around re-billing and white-labeling rather than features.

One billing detail worth knowing before you build: a message counts as one segment unless you use the Agent Node with its expanded tool and instruction limits, in which case you are billed token costs instead. A workflow heavy on Agent Node calls can cost more per message than the headline rate suggests. 👉 [Check the current plan terms and message allowance](https://closebot.com/plans?fpr=li87)

## The "from $99 a month" problem in this category

Starter prices in this market are routinely the price of a configuration that will not do your job.

Frontivo's page says bookings are included in every plan, "from $99/month for phone answering and $299/month for the all-in-one plans." Its own plan table lists Phone Only at $199 a month, with $99 corresponding to the single-channel Text, Instagram, Messenger and Email tiers. Treat the table as the real number. The 14-day trial needs no card, which is genuine.

MagizAI starts at $10 a month and has no free plan. For that price you get a bot whose availability comes from its own booking form, no Google Calendar or Outlook sync, no payments or deposits, a ceiling of five WhatsApp numbers per workspace, and an explicit statement that it makes no HIPAA or similar compliance claim. The $10 is accurate; it just buys a booking system you maintain by hand.

Acuity's Booking Assistant, which recommends services and checks availability in natural language, exists only on Premium, the highest tier. A cheaper Acuity plan gives you a good scheduler without the conversational layer.

The habit that saves money here is simple: price the configuration that performs your task, not the number in the first sentence of the page.

## Limits that only appear in the FAQ

These are the details that decide whether a tool survives contact with a real week.

**HeyKiko** sends no reminder before an appointment yet. Its WhatsApp confirmations and reschedules are free-text messages, which puts them inside Meta's 24-hour customer service window, so a confirmation sent the next morning may not arrive as a normal message. Google Calendar is the only calendar it connects.

**MagizAI** takes no payment and no deposit, so you collect the way you do today. A blocked afternoon has to be closed inside MagizAI as well as wherever you actually blocked it. Clinic templates avoid medical questions and symptom discussion by design, and the company does not claim HIPAA compliance.

**Frontivo** runs one calendar per account, with each location set up as its own business and a single login across locations still listed as coming soon. Automatic reminders only go out on plans that include phone calls: Phone Only, Phone Lite, Starter and Growth. It never touches money, so a deposit is a link to your own Stripe, PayPal or Square account that your team marks paid by hand.

**CloseBot** sells no refunds, meters messages, and puts the booking logic inside a flow builder that rewards patience. More on that below.

## What users actually report

CloseBot's public reviews are mixed in a way that reads as honest rather than alarming. On Trustpilot, a November 2025 reviewer calls it too complicated with features that keep changing and not worth the cost; a September 2025 reviewer credits it with handling what HighLevel's own AI does not; a June 2025 reviewer complains about support responsiveness and lost chat history. On G2, reviewers single out the flow builder's granularity, the HighLevel integration, the ability to run one bot across multiple subaccounts without redeploying, and the free tier as a low-risk start. One notes missing features but praises the API for building around them.

The sample is small and self-selected. What it does suggest is a profile: people who invest in the builder get a lot out of it, and people who want a plug-in-and-go receptionist bounce off it.

## Who should buy CloseBot, and who should walk away

Buy it if you run an agency selling AI receptionists and want white-label, re-billing and a per-message cost you can mark up. Buy it if your business already runs on HighLevel or HubSpot and you want booking to land in the CRM your staff use, with node-level control over how the conversation goes. Buy it if you would rather pay per message than per seat, because a busy month costs more and a quiet one costs less.

Walk away if you are a solo clinic or salon that wants a bot reading Google Calendar out of the box, sending reminders, and taking a deposit without extra plumbing. Walk away if an unpredictable monthly bill is a problem, since usage metering cuts both ways. Walk away if you might want your money back, because there is no refund policy to fall back on.

## FAQ

**Do I need Google Calendar to use CloseBot?**
Not according to what the company publishes. Booking runs through your CRM, with HubSpot and HighLevel named as native integrations. If your calendar is Google and nothing else, confirm the connection path directly before you pay.

**Can it book appointments on WhatsApp?**
CloseBot's plans page and docs describe conversational booking through connected CRMs. Channel coverage beyond that is not spelled out on those pages, so ask specifically which channels your plan includes rather than assuming.

**Does it take deposits or payments?**
Nothing on the plans page describes payment collection. Deposits are usually handled by the CRM or a payment link, which is worth confirming for your setup.

**How much does it cost to start?**
Free, with 100 messages a month included and $0.08 per message beyond that. Paid plans come with a 7-day trial before billing starts, and there are no refunds once you are charged. 👉 [Start the 7-day trial on a paid plan](https://app.closebot.com/a?fpr=li87)

**How long does setup take?**
Reviewers describe the initial setup as quick and the flow builder as where the real time goes. Budget an afternoon for a simple booking flow and longer if you are branching by service, location or qualification question.

## Picking your plan

Running an agency and reselling to clients? Agency, because re-billing and white-label are the whole point and $0.012 per message leaves room for markup. Running one business on HighLevel or HubSpot? Start Free, prove the flow books correctly, then move to Business once you are past 100 messages a month. Testing whether conversational booking works for your industry at all? Free, and stay there until the bot has booked something real.

Before you enter a card, confirm two things in writing: which calendar the appointment is written to and whether busy blocks there suppress the slots the bot offers, and what your monthly message volume looks like at current traffic, because that number decides whether metering helps or hurts you.

👉 [Compare CloseBot's Free, Business and Agency plans](https://app.closebot.com/a?fpr=li87)
