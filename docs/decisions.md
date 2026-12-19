# Decision Log

This file records important product decisions and the reasoning behind them. Unresolved questions belong in the product concept document until a decision is made.

## 2026-12-01 — Project begins as a concept repository

**Status:** Decided

The repository will first document the cafe vision and explore prototypes. There is no physical cafe or committed business model yet.

**Reasoning:** Building the concept in stages allows the experience to be tested before investing in a full production system or physical location.

## 2026-12-01 — No membership model selected yet

**Status:** Superseded on 2026-12-18 by "Membership: public by day, members-only after hours" below

Possible models include an open cafe, member-priority cafe, membership-based cafe, or hybrid access.

**Reasoning:** The membership model strongly affects access control, pricing, capacity, and the atmosphere of the space.

## 2026-12-01 — Social participation should be opt-in

**Status:** Initial principle

Customers should be able to hide their character, disable profile discovery, and disable nudges.

**Reasoning:** The cafe should support connection without making customers feel watched or obligated to socialize.

## 2026-12-01 — No open-source license selected

**Status:** Deferred

The repository will not include a license until the owner decides whether the project or any part of it should be shared publicly.

## 2026-12-18 — Name: ∑-thing

**Status:** Decided (working name)

The cafe is called **∑-thing**: the summation sign followed by "thing", read as "Something". GitHub repository names, domains and app stores generally do not accept the ∑ symbol, so a plain-text version is needed wherever the symbol cannot be used.

- The repository is named `cafe-thing` as a placeholder.
- A plain-text slug for domains, app names and code (for example `sum-thing`) is still to be chosen.

**Reasoning:** The symbol is part of the cafe's identity, but the project needs a name that works in ordinary technical systems.

## 2026-12-18 — Membership: public by day, members-only after hours

**Status:** Decided for the first version (can be revisited)

The cafe is open to everyone during the day and members-only in the evening, roughly 7:30 pm to 1:00 am. Entry during member hours uses a tap-to-enter door, where a member taps their phone to unlock it.

A weekday-members-only, weekends-open model was considered and set aside for now.

**Notes:**

- Door hardware and phone credentials are not chosen. Phone support differs between iPhone and Android, so verify with an access-control vendor before designing around one approach. QR code or Bluetooth unlock are fallbacks.
- The door should restrict entry only. Exit must always be free, for fire-safety reasons.
- Exact hours and local late-night requirements still need to be checked.

**Reasoning:** A public daytime cafe supports daily operations, and a members-only evening makes membership a benefit that does not depend on members alone filling the space. The social features are most visible when most people in the cafe are members.

## 2026-12-18 — Every customer has an account; guests appear as NPCs

**Status:** Decided

All customers are expected to have an account. A quick "Enter as guest" option exists, but a guest appears only as an anonymous NPC avatar and shows no profile information. Social features are therefore a membership feature in practice.

**Open detail:** How walk-ins who do not open the app are shown on the seat map (for example, staff marking a seat as occupied).

**Reasoning:** This is a passion project that is not focused on profit, so a complete experience for account holders matters more than capturing every visitor.

## 2026-12-18 — One backend, two front-ends

**Status:** Decided

- A **customer app** (phone-first) for the seat map, character, ordering, membership, and social features.
- A **staff dashboard** for scheduling, orders, seating, memberships, announcements, and moderation. It will probably be web-based so it works on a counter tablet or laptop, but the exact form is not yet decided.
- Both use **one shared backend and database**, so employee and customer data stay in sync.
- Role-based permissions apply to staff, as described in the product concept.

**Reasoning:** Two native apps would double the maintenance for a small project. One backend gives separate, work-focused tools without duplicate data.

## 2026-12-18 — Seat presence: periodic "Still here" check

**Status:** Decided direction; implementation to be confirmed

Roughly every 30 minutes, the app sends a notification that the customer can answer with a quick "Still here" action without opening the app. Staff can also check the floor in person and correct seat data from the admin account at any time.

**Open details:**

- A notification with a quick-action button is the most realistic way to do this. Whether a home-screen widget can be refreshed in response to a notification differs between iPhone and Android and needs checking.
- What happens when there is no response (for example, mark the seat "unconfirmed" first, then release it after a grace period).
- Leaving the seat automatically is preferred over tracking phone location, to avoid keeping location history.

**Reasoning:** Staff verification means the seat map only has to be good, not perfect, and a light check avoids phantom occupied seats without tracking customers.

## 2026-12-18 — Employee tags and Discord-style status

**Status:** Decided

- Employees keep an employee tag at all times. The tag shows **On shift** while they are scheduled and **Not working · just visiting** when they are in the cafe off the clock.
- Every user can set a presence status (Online, Idle, Do not disturb, Invisible) and a custom status with an emoji and a short line of text, like Discord.
- Presence status, profile visibility (private, visible, open to connect) and music sharing are three separate settings.

- Former employees who still visit can carry a **Visiting legend** tag instead.
- Social links are optional. Each person chooses to show them on their profile, share them only when they accept a nudge, or not share them at all.

**Reasoning:** Staff who drop by on their days off are still part of the cafe, but customers should be able to tell whether they can ask them for something.

## 2026-12-18 — First test layout: a neighborhood boba shop

**Status:** Decided for the prototype

The first prototype uses the floor plan of a boba shop the owner used to work at and still visits: five round tables along one wall, about 17 chairs, two staff stations behind a counter, a kitchen, storage, a restroom, and an entrance at the bottom left. The plan is in `prototype/index.html`.

Customers in the prototype are sample people. The staff roster uses first names supplied by the project owner, and their profile settings are placeholders, not real preferences. The repository is public, so swap those names for placeholders if the repository stays public. Get the shop owner's permission before using the real shop's name, or before showing the prototype to the shop's customers.

**Reasoning:** A real, familiar layout gives the seating map realistic proportions without needing the future cafe to exist.

## Open decisions

- What is the plain-text slug or domain name for ∑-thing?
- What is the minimum useful app?
- Which features require a real cafe to test?
- Should the app support one cafe or multiple locations?
- What customer data is necessary for operations?
- Which features belong in the first prototype?
- Which door-entry system will be used, and what does it cost?
- What is the grace period after a missed "Still here" check?
- How are walk-ins without the app shown on the seat map?
