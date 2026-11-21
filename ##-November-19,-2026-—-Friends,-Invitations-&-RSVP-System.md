

Completed a major social-events milestone for Hangout.

### Completed
- Added a real friend system between registered users.
- Replaced hardcoded event friends with actual accepted friends.
- Added event invitations between users.
- Added Accept and Decline RSVP functionality.
- Accepted events now appear under **Your Events**.
- Events distinguish between **Hosting** and **Going**.
- Added shared attendee lists showing Host, Going, Pending, and Declined statuses.
- Allowed accepted attendees to view the event guest list while keeping event editing/deletion restricted to the host.
- Fixed event deletion so related invitation records are removed correctly.
- Tested the complete flow using multiple accounts.

### Current Progress
The main event/social flow is now functional:

User → Friend → Create Event → Invite → RSVP → Shared Event

The next major milestone is the **expense splitting system**, which will allow attendees to record expenses, select who paid, split costs between participants, and calculate balances between users.