# ∑-thing (Cafe App)

The cafe's working name is **∑-thing** (read "Something"). This repository is named `cafe-thing` because repository names cannot use the ∑ symbol.

A future cafe ecosystem combining a real-world cafe with a playful digital world.

The long-term vision is a calm, community-focused cafe where the physical space and companion app work together. Customers may be able to view live seating availability, order drinks, earn rewards, customize digital characters, discover optional social connections, and share music.

This repository is currently being used to document the concept and explore the product before a physical cafe exists.

## Current status

**Phase:** Concept and planning

The project is not yet connected to a real cafe. The first goal is to define the experience, identify the smallest useful prototype, and make thoughtful decisions about privacy, membership, and social interaction.

## Documentation

- [Product concept](docs/cafe-app-concept.md)
- [Roadmap](docs/roadmap.md)
- [Decision log](docs/decisions.md)

## Prototype

[`prototype/index.html`](prototype/index.html) is a clickable seating map built on a neighborhood boba shop's floor plan, with sample people only. Open the file in a browser. It has an outside view, an inside view and a staff view, a simulated clock with the members-only door rule, and the "Still here" seat check.

## Guiding principles

- Atmosphere over maximum capacity
- Social connection without social pressure
- Privacy and consent by default
- A playful digital layer that enhances the cafe
- Build in small stages before a physical cafe exists

## Direction so far

- Public during the day, members-only in the evening (about 7:30 pm to 1:00 am), with a tap-to-enter door
- One backend with two front-ends: a customer app and a staff dashboard
- Seat presence confirmed by a periodic "Still here" notification, with staff able to correct the map

## Future development

The technical stack and first prototype will be chosen after the core experience is better defined.
