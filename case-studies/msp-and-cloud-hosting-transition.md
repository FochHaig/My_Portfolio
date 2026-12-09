# Moving a CPA firm to one cloud hosting and managed IT provider

A 40-person US CPA and registered investment advisory firm, 2026. I led the project and was the firm's point of contact with the vendors. The new environment has been live since November 27, 2026.

## Background

The firm's IT was split between two vendors. A cloud host ran the hosted desktops, the tax software, QuickBooks and the shared file drive, and it also controlled the office firewall. A separate managed service provider handled the help desk, resold and administered Microsoft 365, backed up email, and looked after the office switches and Wi-Fi.

When a document management product on the hosting platform reached end of life, leadership decided to leave both vendors and move everything to one provider. That meant moving 40 staff, 22 hosted desktop users, 18 managed PCs, 15 external QuickBooks users, a Linux VM, the Microsoft 365 licenses, the backups and the office network.

The partners decided scope and budget, the compliance officer owned the regulatory requirements, and outside counsel reviewed the contract. My job was to get each of them what they needed to decide, then carry those decisions to the vendors.

## What I did

### Vendor evaluation

I compared three providers on the same scope and rebuilt the comparison every time the scope changed, including when coverage went from 30 users to 40 and when security and network add-ons came in. Along the way I caught counting errors before they got priced. The hosted desktop users were already part of the 40 staff, the external QuickBooks users were clients, and remote workers on personal or employer-of-record devices weren't firm endpoints.

I also priced buying a firewall against renting one from the provider and gave the partners both options.

### Due diligence

Before signing, I asked for the provider's SOC 2 report, their insurance certificate and written disclosure of who would get administrator access, and I ran an entity registration search on them.

### Contract

I checked the contract schedules against the quote line by line and got the provider to fix what didn't match. The endpoint rate was wrong. External users and the Linux VM were missing. Onboarding wasn't shown at no cost, the service plan wasn't named, and the uptime commitment said 99.9% where the quote said 99.99%. I also got the billing start dates moved to line up with cutover.

Parts of the security pitch were vague, so I asked who actually responds to alerts overnight and what the endpoint protection does when nobody is watching. With those answers, leadership turned down a paid overnight monitoring add-on and asked for automatic isolation of high-confidence threats to be written into the security schedule.

### Discovery

The firm had no documentation of its own environment, and what existed sat with the vendors. I pulled the firewall model, internet circuit speeds, network equipment list, license renewal dates and mailbox inventory out of vendor portals, invoices and the Microsoft 365 admin center. Then I reconciled 60 Microsoft 365 licenses and 90 mailboxes against the staff directory and built a review sheet so the partners could decide what to keep before the move.

### Working with people

I collected what I needed from the outgoing vendor without tipping them off about the move, and left the timing of the notice to leadership. I brought the compliance officer in on data retention, overnight monitoring and the cyber insurance questions.

## Launch

Cutover was scheduled for Thanksgiving. The provider's first launch attempt failed, and we went live the next day.

During and after launch I worked mostly as the project manager, going back and forth between the provider and staff on issues as they came up. I also helped where I could to make the switch easier, including short tutorials on how to use the new environment.

## What I'd do differently

I'd take a full inventory before asking for quotes. Several facts came out after the quote was already on the table: who owned the firewall, that network support wasn't included, that installing the firewall needed someone on site for a day, that the new backup kept 30 days of history where the old one kept everything, that a Microsoft 365 license renewal fell right after the planned cutover, and that the firm had 90 mailboxes against the 40 in the price. We caught each one in time, but together they put the monthly cost about 16% over the original quote.

I'd keep one list of open items with an owner, status and date for each. Without it, some questions got asked twice.

I'd also confirm who at the firm holds administrator access on day one. The outgoing vendors held the Microsoft 365 admin role and the firewall login, which made leaving them slower and riskier.

## Checklist I'd reuse

1. Take inventory: people and external users, every device and who owns it, network equipment and internet circuits, Microsoft 365 licenses, mailboxes, domains and admin accounts, backups and retention, current security tools, compliance requirements, and the current vendors' notice periods and renewal dates.
2. Write one page of requirements covering user counts, retention, after-hours response, expected growth over three years, and anything that has to be in the contract.
3. Get every vendor to price the same scope, line by line. For each security feature, ask whether it's software only or includes people, and during which hours.
4. Reconcile the quote to the contract schedules line by line. Check when billing starts, auto-renewal, annual increases, how data comes back and who owns the equipment. Brief legal early.
5. Build the timeline around the dates that can't move, like license renewals and notice deadlines. Schedule hardware and on-site work, budget for overlap billing, and clean up licenses before the new vendor counts them.
6. After cutover, document the environment, keep a renewal calendar, and use the contract's periodic reviews.
