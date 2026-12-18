# Cafe App — Product Concept

## Vision

Create a calm, community-focused cafe where the physical space and a companion digital world work together. The app should help customers order, manage memberships, discover the cafe's live atmosphere, and connect with one another without making anyone feel pressured to socialize.

The long-term dream is a cafe designed around atmosphere and belonging rather than maximum crowding. The app should support that vision by making the space feel intentional, personal, and alive.

## Core Concept

Every customer has an account and an optional digital character. The cafe itself is represented as a virtual, Animal Crossing-inspired space. When a customer sits at a table, they scan the table's NFC tag, and their character appears at that seat on the virtual map.

The app combines:

- Membership and account access
- Live seating and capacity information
- Cafe ordering and receipts
- Loyalty points and rewards
- Digital profiles and social discovery
- Music sharing through Spotify
- Employee scheduling and administration
- Storewide announcements

## Customer Experience

### Account registration

Customers create an account to use the app. Their account may include:

- Display name and profile information
- A customizable digital character
- Instagram or other social links
- Optional Spotify connection
- Privacy and social-discovery settings
- Membership status, order history, receipts, and points

Personal-data collection and monetization should remain a future business decision. The product should prioritize clear consent, transparency, and user control.

### Digital character

Each customer can create a character that represents them in the cafe's virtual world. The character can:

- Appear at the customer's current seat
- Show whether the customer is open to meeting people
- Display their current music when Spotify is connected
- Move around the virtual cafe for in-store browsing

### NFC seating

Each seat or table has a unique NFC tag. When a customer scans it:

1. The app confirms the customer is at the cafe.
2. The selected seat becomes occupied.
3. The customer's character appears at that seat.
4. The live seating map updates.
5. Employees can associate orders with that customer's table.

The system should support leaving a seat, changing seats, and automatic expiration or confirmation if a customer forgets to check out.

**Still-here check:** About every 30 minutes, the app sends a notification with a quick "Still here" action, so the customer can confirm without opening the app or being distracted. Staff can also check the floor in person and correct seat data from the admin account at any time. See the [decision log](decisions.md) for open details.

### Live availability

People outside the cafe can see a privacy-safe live map showing:

- Which seats are available
- Which seats are occupied
- General capacity and busyness

Visitors outside the cafe should see occupied seats as anonymous silhouettes or shadows. They should not see the identities or profiles of customers inside.

### In-store social world

Customers who are physically inside the cafe can view the active virtual space and see the profiles of customers who have chosen to be discoverable.

Each customer should control their visibility with settings such as:

- Invisible / private
- Visible but not socially available
- Public profile and open to connection
- Allow or block nudges

The goal is to make social interaction possible without making it expected.

### Nudges

An in-store customer may send another customer a gentle virtual introduction, such as:

> “Alex wants to get to know you.”

Recipients can accept, ignore, or block future nudges. Nudges should be disabled by default for users who do not want to participate, and the app should include reporting and blocking tools.

### Music and Spotify

Spotify integration is optional. If enabled, a customer may:

- Show what they are currently listening to
- Let other customers view their current music
- Allow others to join or explore their music world, subject to Spotify's capabilities and permissions

The app should treat music visibility as a separate privacy setting from general profile visibility.

## Membership Possibilities

The cafe may eventually support one of several models:

1. **Open cafe:** Anyone can visit; an account is needed only for app features.
2. **Member-priority cafe:** Anyone may visit, but members receive better access, reservations, rewards, or seating options.
3. **Membership-based cafe:** An active membership is required to enter or use the main space.
4. **Hybrid access:** The cafe has public hours, member-only hours, or member-only areas.

The app could verify membership status and show access permissions, but the final model should be decided after considering demand, operating costs, legal requirements, and the desired atmosphere.

**Current direction (first version):** Hybrid access. The cafe is public during the day and members-only in the evening (about 7:30 pm to 1:00 am). Members enter by tapping their phone on the door. The door restricts entry only; exit is always free. A weekday-members-only model was considered and set aside for now.

Every customer is expected to have an account. An "Enter as guest" option shows the guest only as an anonymous NPC avatar with no profile information. Social features are therefore most visible when most people in the cafe are members.

## Ordering and Loyalty

Customers should eventually be able to:

- Browse the menu
- Order for pickup or table delivery
- Pay in the app
- Receive digital receipts
- Track order status
- Earn and redeem points
- Save favorite orders

Employees should be able to see the customer's active seat or table so orders can be delivered directly to them.

## Employee and Admin Features

Staff use a separate, work-focused **staff dashboard** (probably web-based) that shares one backend and database with the customer app, so employee and customer data stay in sync.

Employees may have profiles with role/status labels such as:

- Owner
- Manager
- Employee
- Visiting employee
- OG customer
- Customer

Authorized staff should be able to:

- Create and manage employee schedules
- View staff availability
- Manage seating and capacity
- View and fulfill orders
- Send storewide announcements
- Manage memberships, points, and customer accounts
- Moderate profiles, social interactions, and reports

Role-based permissions will be important so that employees do not automatically have owner-level access.

## Potential Business and Analytics Uses

The seating system could provide anonymized information about:

- Busy and quiet hours
- Average visit duration
- Seat popularity
- Table turnover
- Ordering patterns
- Membership usage
- Demand for events or reserved areas

Analytics should be aggregated where possible and communicated clearly to customers. Identifiable location history should not be collected or retained longer than necessary.

## Early Product Priorities

### Phase 1: Concept and prototype

- Define the cafe's atmosphere and rules
- Design the virtual cafe map
- Create sample digital characters
- Prototype the seating map with fake customers
- Decide the first privacy and visibility settings

### Phase 2: Basic cafe app

- Account registration and login
- Customer profiles
- Digital character creation
- Live seat availability
- NFC seat check-in and check-out
- Basic admin dashboard

### Phase 3: Cafe operations

- Menu and ordering
- Digital receipts
- Loyalty points
- Table delivery workflow
- Employee accounts and scheduling
- Store announcements

### Phase 4: Social and music features

- In-store profile discovery
- Nudges and connection requests
- Blocking and reporting
- Spotify integration
- Music visibility and shared listening features

### Phase 5: Membership and real-world deployment

- Membership plans
- Access control
- Reservations or member-only hours
- Analytics and operational testing with a real cafe

## Important Open Questions

- Which door-entry system will be used for member hours?
- How are walk-ins who do not use the app shown on the seat map?
- Should customers be able to reserve specific seats?
- What is the grace period after a missed "Still here" check before a seat is released?
- Can customers check in without ordering?
- Should social discovery require mutual consent before profiles are visible?
- What exactly does “join their music world” mean within Spotify's technical limits?
- Will the app be built for one cafe first or support multiple cafe locations?
- Which data is essential for operations, and which data should never be collected?
- What is the minimum useful version that could be tested before owning a cafe?

## Product Principles

- Atmosphere over maximum capacity
- Social connection without social pressure
- Privacy and consent by default
- Simple physical interactions, such as tapping an NFC tag
- A playful digital layer that enhances the cafe instead of replacing it
- Buildable in small stages before a physical cafe exists

