# Pricing Lab — Privacy Policy

Effective date: December 2, 2026 · Applies to extension version 1.21.0 and later

Pricing Lab is a Chrome extension that helps Turo hosts read the prices on their
own host calendar, calculate an explainable pricing recommendation, and apply a
price they have approved back to that calendar. "We" means Pricing Lab,
McKinney, Texas. Use of Pricing Lab is also governed by the
[Terms of Service](https://turopricinglab.com/terms/). The same policy is
published at https://turopricinglab.com/privacy/.

## What the extension reads

When you open the extension or press a control inside it, it may read
information visible on the Turo page you are on, including:

- the page URL and listing ID;
- vehicle year, make, model, trim and visible features;
- selected trip dates and trip length;
- the displayed trip total and derived daily average;
- included mileage and overage rate;
- pickup location, rating and trip count when visible;
- the per-day prices, booked status and custom/dynamic status shown on your own
  host calendar.

If you use the optional Compare feature, it also reads publicly listed prices of
comparable cars from Turo's own search results, and your own vehicle list so
your listing can be excluded from your own market median.

Nothing is read on a timer, on a schedule, or on any site other than turo.com.
Every read starts with something you pressed.

One thing does outlive the popup, and it is worth stating plainly: a **Compare**
run you started keeps working after you close the popup. It finishes reading
Turo's search results, saves the result for you to come back to, and marks the
toolbar icon when it is done. It stops on its own when it finishes. Nothing else
in the extension continues after the popup closes, and closing the popup never
starts anything.

## What the extension writes

Pricing Lab can change prices on your own host calendar. This is not automatic
and never happens in the background:

- every change is previewed on the page, showing the current value and the new
  value, before anything is saved;
- nothing is saved until you click Apply;
- there is no scheduled, unattended or background repricing.

## What is stored on your device

The following are stored in Chrome local extension storage on your own
computer:

- your pricing rules, floors and settings;
- up to 250 captured quote snapshots;
- your most recent calendar scan;
- a log of price changes you applied;
- your Pro license status;
- a random install identifier, which is not derived from anything personal and
  is not linked to your identity;
- a separate random id for install attribution, and how you found Pricing Lab
  (see "How you found Pricing Lab" below);
- any feedback message that could not be sent at the time you wrote it.

You can clear snapshot history with the Clear button, or remove all extension
data by uninstalling the extension.

## What leaves your device

By default, captured page data and pricing settings stay on your device. Four
optional features transmit data, each only when you actively use it. A fifth,
automatic error reports, sends failure codes and counts (never prices, dates or
which car) when an apply or a calendar scan fails, unless you turn it off. It is
described after the four.

**1. The Pro AI pricing assistant.** When you submit a question, the extension
sends that question plus a compact summary of your own captured pricing,
calendar and competitor data to our proxy server at
`host-pricing-lab-proxy.vercel.app`. The proxy relays it to our AI provider,
Anthropic, and returns a text answer. If you never open the assistant, this
never happens.

**2. The Feedback tab.** When you write a bug report or feature request and
press Send, the extension sends:

- the message you typed, whether it is an issue or a request, and your Yes/No
  answer if you opened the sheet from the question shown after a bulk apply
  (that question sends nothing by itself);
- an optional reply email, if you choose to enter one — it can be left blank
  and the report will still send;
- a short list of non-identifying diagnostics: the extension version, whether
  you are on the free or Pro plan, a coarse page category such as "host
  calendar", the number of days in your last scan, the number of saved
  snapshots, and the last error message, if any;
- the random install id, used to limit each install to a few reports a day;
- **only if you tick the off-by-default "Attach my last calendar scan" box:**
  the dates in your current pricing window, the price on each day, your own
  floor for each day, and whether each day is booked or below your floor.

The panel shows a "What gets sent" list generated from the actual data being
sent, so it always matches the payload. Reports are stored on Upstash and posted
to a private chat channel (Discord or Slack) that the founder reads.

**3. The founder check-in.** The welcome page and, once, the popup offer an
optional email box: "Want a hand setting your prices?" If you type your email
and press Email me, the extension sends your email, a random install id, where
you signed up (welcome page or popup), whether you're on Free or Pro, and the
extension version. Nothing from your Turo calendar is included.

We then send up to three short emails from hello@turopricinglab.com or
turopricinglab@gmail.com: a quick
start note right away, a check-in three days later, and, only if you're still on
the free plan, a note about Pro after a week. Before that last one we check our
Stripe account for a subscription under your address, so paying hosts don't get
it. Every email has an unsubscribe link, and replying "unsubscribe" works too.

The emails are delivered by Resend or by Google (Gmail). Their timing is handled by Upstash
QStash, which receives only the random install id and which email is due, never
your address. An email you type into the Feedback tab is never added to this
list; it is used only to reply to that report.

**4. Billing.** If you choose to upgrade to Pro, the extension contacts
ExtensionPay (`extensionpay.com`), our third-party billing provider, to open
checkout and verify license status. Payment is processed by Stripe through
ExtensionPay. We never see or store your card details. No Turo page data or
pricing settings are sent to ExtensionPay.

**5. Automatic error reports (on by default; you can turn them off).** When a
price apply or a calendar scan you started fails or only partly works, the
extension sends a short report so the problem can be fixed without waiting for
you to write it up. It contains only:

- a failure code for each batch that didn't go through, chosen from a fixed
  list written by us (for example "load_timeout"), with how many days that
  batch covered, how many were confirmed or left alone, and how long it took;
- how many days were attempted and set, and how many batches and cars;
- how many days of your pricing window the scan read, and, for a scan that
  failed, how many passes it made and how many days it needed;
- timing: how many times the calendar was scrolled and how long the extension
  waited for Turo to load;
- for a day whose selection couldn't be confirmed: whether it read as
  selected, where Turo's count of selected days was read (its Update button,
  the editor's text, a sweep of the calendar, or nowhere), that count before
  and after, whether Turo's editor and its Update button were found, how long
  the press waited (a range such as "2.5–6s"), and which safety check stopped
  it;
- the Turo page's width as a range (under 700, 700–999 or 1000+ pixels), and
  how many planned days Turo showed at a moved position;
- the extension version, Free or Pro, and whether it ran in the popup or the
  side panel;
- a random id used only for error reports, and the time. It is not the install
  id the Feedback tab, the check-in emails and the assistant use, so a report
  can't be tied to an email address you gave us.

It never contains prices, dates, floors, your Turo URL, which car it is, Turo's
own messages, or anything you typed. The Feedback tab shows this list, generated
from the report's own fields, under "What an error report contains", next to the
"Send anonymous error reports" switch that turns them off. At most six are sent
per day.

### How you found Pricing Lab (install attribution)

To learn which posts, searches and partners bring hosts who install and stay, the extension sends a few small records to our service on Vercel, which stores them in a Postgres database hosted by Neon. Each carries a random id made only for this (not the install id used for check-in emails), the extension version, and one of the following:

- **Install:** that the extension was installed.
- **How you reached the site:** only if you visited turopricinglab.com in this browser in the 30 days before installing. Right after install the extension opens turopricinglab.com/welcome/, which hands it the visit record the site kept in your browser (`hpl-visit`, see "The website"): the campaign tags in the link you followed (such as `utm_source=reddit`), the name of the referring site (such as google.com, never the full address), the first page you opened, and the date. The extension keeps the first record it gets, then opens its own setup page.
- **Your answer:** if you answer the optional "How did you find Pricing Lab?" question on the setup page, your choice and anything you typed under "Something else" (at most 60 characters).
- **Payment:** if you subscribe to Pro, the plan name and a one-way SHA-256 hash of the email ExtensionPay has for you. The address itself is not sent.

Separately, Stripe notifies our service when a subscription starts, changes or ends. The service stores the subscription's id, customer id, status, price, billing interval, the promotion code or coupon used, its dates, and the same kind of hash of the customer's email, not the address or name. Matching the two hashes is what links a subscription to how its subscriber found Pricing Lab. A new subscription is announced in the founder's private chat channel with that channel and code, never the subscriber's name or email. Nothing from your Turo calendar, prices or settings is part of any of this. These records are kept while Pricing Lab operates and are deleted on request: email turopricinglab@gmail.com with "Privacy request" in the subject.

## What is never transmitted

- Your Turo password. The extension never requests or stores it.
- Cookies, session tokens or authentication credentials.
- Your general browsing history.
- Your full Turo URL. Before any feedback leaves your device the URL is reduced
  to a coarse category such as "host calendar" or "search results", because a
  Turo URL contains a vehicle identifier.
- Which vehicle a report relates to, your name, or anything from your Turo
  account.
- Payment card details.
- Screenshots or images. The extension has no ability to capture your screen.

## Retention

Feedback reports, including any optional email and any attached calendar scan,
are retained for up to 400 days and then deleted automatically. Automatic error
reports are retained for up to 90 days. Check-in
signups are retained for up to 400 days, or until you unsubscribe. When you
unsubscribe we delete your signup and keep only a one-way hash of your address,
which is what lets us keep honoring the opt-out. AI assistant questions are not
retained after the answer is returned; only an anonymous
per-install spend counter is kept, so the monthly usage cap can be enforced.

## The website

turopricinglab.com uses no ad networks, no tracking pixels and no cookies. It
counts visits with Vercel Web Analytics (the page viewed, the referring site, any
campaign tags in the link, approximate location, browser, operating system and
device type; no cookie, and a visit can't be tied to a person). It stores two
things in your browser's local storage: your light/dark theme choice
(`hpl-theme`) and, for 30 days from your first visit, how you found the site
(`hpl-visit`: the campaign tags in the link you followed, the referring site's
name, the first page you opened, and the date). The site never sends `hpl-visit`
anywhere; only the Pricing Lab extension can read it, once, if you install it
(see "How you found Pricing Lab"). It is hosted on Vercel, which keeps
standard server logs such as IP address and browser type for security and
operations. The contact form sends the name, email, topic, subject and message
you enter to Web3Forms, which emails it to us; we use it only to reply.

## Sharing

We do not sell, rent, or trade any of this information, and we do not share it
for cross-context behavioral advertising. We do not use it for advertising,
profiling, or credit-related decisions. It is shared only with service
providers acting for us, and only for the purposes described: Vercel to host
our proxy server and website, Upstash to store data and schedule emails,
Neon to store Pricing Lab accounts and install attribution records, Anthropic for the AI assistant, ExtensionPay and Stripe for billing (and subscription updates for attribution), Resend or
Google (Gmail) to deliver check-in emails, Web3Forms for the website contact
form, and a private Discord or Slack channel for feedback and error-report
notifications. Turo is
not a service provider: the extension reads Turo pages in your browser and
sends nothing to Turo except price changes you approve.

## If Pricing Lab is sold

If Pricing Lab or its business is sold or merged, the new owner must keep to
this policy for the data it receives, or ask before using that data in a new
way. We will email Pro subscribers and check-in subscribers before the
transfer.

## Your choices

- The Feedback email field is optional; leave it blank to report anonymously.
- The check-in email box is optional and sends nothing unless you fill it in.
  To stop the emails, use the unsubscribe link in any of them, reply
  "unsubscribe", or write to turopricinglab@gmail.com.
- The calendar-scan attachment is off by default and must be ticked each time.
- Automatic error reports can be turned off with the "Send anonymous error
  reports" switch in the Feedback tab.
- The AI assistant is optional and only runs when you submit a question.
- To have a feedback report deleted before its retention period ends, email
  turopricinglab@gmail.com with the report id shown when you sent it.
- To see, correct or delete anything we hold about you (a check-in signup, a
  feedback report, a contact message, or assistant usage counters), email
  turopricinglab@gmail.com with "Privacy request" in the subject. We answer
  within 30 days and do not charge for it. Billing records held by ExtensionPay
  and Stripe are kept as the law requires; we can help with requests about them.

## Security

The extension requests only the permissions required for its single purpose.
All executable code is packaged with the extension; no remote code is loaded or
evaluated.

## Children

Pricing Lab is for adult vehicle hosts. It is not directed to anyone under 18,
and we do not knowingly collect information from children.

## Changes

The effective date at the top changes with every update. Material changes are
published here and on turopricinglab.com, noted in the
[changelog](https://turopricinglab.com/changelog/), and emailed to Pro
subscribers and check-in subscribers before they take effect.

## Contact

turopricinglab@gmail.com. Use email for anything personal or for a privacy
request. General questions can also go to
https://github.com/ralfarra/host-pricing-lab-privacy/issues, which is public.

## Trademark disclaimer

Pricing Lab is an independent project and is not affiliated with, endorsed by,
or sponsored by Turo. "Turo" is used descriptively to identify the marketplace
the extension supports.
