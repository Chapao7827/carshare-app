# CarShare verification checklist

These are the end-to-end checks to run after Supabase is configured. The local workspace has not been connected to the project, so none of the remote steps below are marked complete.

## Access and invitations

- [ ] A new member receives an email code, signs in without a password, redeems a valid invitation, and appears in the group's member list.
- [ ] A wrong, expired, revoked, or already redeemed token is rejected; the raw token is not present in the `invite_links` table.
- [ ] A seventh member cannot join; only the owner can create, list, or revoke invitations.
- [ ] A member can change their display name, and the new name appears for every member.

## Bookings and sync

- [ ] Two separate signed-in devices see the same booking shortly after it is created.
- [ ] Non-overlapping bookings succeed; overlapping active bookings are rejected even if submitted at nearly the same time.
- [ ] A weekly series creates the expected weekday occurrences and rejects conflicts atomically.
- [ ] A member can cancel their own booking; another member cannot edit or cancel it.

## Takeover requests

- [ ] A member requests a time takeover, and only the current booking owner can accept, decline, or counter-propose.
- [ ] Accepting moves the booking to the requester and updates its requested time; an accepted counterproposal uses the counter time.
- [ ] A takeover that would conflict with another active booking is rejected and leaves the original booking intact.
