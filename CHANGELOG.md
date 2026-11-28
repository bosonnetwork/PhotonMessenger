# Changelog

All notable changes to Photon are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and Photon is pre-1.0: until 1.0, minor
versions may change APIs, wire formats, and local storage schemas.

## 0.9.0 - 2026-11-28

Built on the Boson Network stack 3.2.1. Requires Android 13 (API 33) or later. Delivery receipts
require a super node running Boson 3.2.1 or later; older nodes continue to work without delivery
receipts.

### Added

- Sender-visible delivery receipts in chat threads and the conversation list. Outgoing messages
  distinguish sending, home-service acceptance, recipient-service or channel-host acceptance,
  delivery expiry, and localized failure outcomes (English and Simplified Chinese) without exposing
  raw server error text. Delivery receipts reflect service acceptance, not device delivery or
  reading.
- Local persistence of delivery receipt state in the embedded Room database (automatic migration
  from schema version 2 to 3), keeping delivery outcomes across restarts and handling receipts
  received before outbox synchronization.

### Changed

- Limit message retry to failed local submissions (`Send not confirmed. Tap to retry`); messages
  already accepted by the home service no longer offer retry.
- Update the Boson client stack (`boson-messaging-client`, `boson-ion-store-client`,
  `boson-director-client`, `boson-higgs`) to 3.2.1.

### Fixed

- Prevent chat list flicker when a newly sent message transitions to its confirmed message ID by
  disabling item fade animations during confirmation.

## 0.8.1 - 2026-10-16

Built on the Boson Network stack 3.2.0. Works alongside the new
[Boson Identity](https://github.com/bosonnetwork/BosonIdentity) app.

### Added

- Identity-first onboarding. A new identity is made on the phone, and you back up its key (as a
  file, a QR code or text) and check the backup before the account is created. An existing identity
  comes in by approving the phone from another device with a pairing code, or by importing its key
  backup.
- Joining with Boson Identity on the same phone: it gives Photon your home node and approves the
  phone as a new device, with nothing to scan or type.
- A public profile card: publish your name, bio, photo and home node so that anyone who knows your
  ID can look them up, update it, or stop publishing it. It goes through the home node's web
  gateway, which keeps announcing it while your phone is off.
- Passphrase recovery. Recovery codes are made when you set a passphrase, and "Forgot passphrase?"
  resets it on your node's web portal or in Boson Identity, with a recovery code, a linked account
  or a passkey. A new passphrase needs at least 8 characters, 5 of them different, and after
  repeated wrong passphrases Photon shows how long to wait before the next try.
- A reminder in Settings until your key is backed up and the backup checked.
- Scanners that recognize every Boson code - super nodes, pairing codes, IDs and key backups - and
  point to Boson Identity for the codes that belong there.
- Accounts listed with their avatar and home node.
- An adaptive launcher icon with a themed-icon layer, and a status-bar icon for notifications.
- A bosonnetwork.io link in About.

### Changed

- **Requires Android 13 (API 33) or later**, which the Boson stack needs.
- The Boson brand theme in light and dark, and Settings in card sections; theme and language are
  chosen in dialogs, and changing the language restarts Photon.
- The profile is kept on the phone first and synced with the home node, so a change made elsewhere
  is never silently overwritten.
- The identity's keys are kept in a vault sealed by an Android Keystore key (AES-256-GCM, in
  StrongBox where the phone has one), with the profile and avatar stored locally.
- User IDs are shown as `did:boson:` IDs.
- Vert.x 5.1.

### Removed

- OAuth sign-in (Google, GitHub) from onboarding: Photon signs in with your Boson keys only.
- Dynamic color.

### Fixed

- A crash on Android 13 phones when Photon first reached its home node's web gateway.
- A Vert.x cache directory left behind on every start.

## 0.5.1 - 2026-09-28

First public release. Built on the Boson Network stack 3.1.2.

### Messaging

- End-to-end encrypted 1-to-1 direct messages.
- Group channels with roles and moderation: create, join, transfer ownership, promote and demote
  members, kick, ban, and rotate the channel session key.
- Channel invitations as a named in-chat card with Join / Ignore actions, or as a shareable bearer
  link.
- Friend requests with direction and state: send, accept, ignore, resend, remove, or block the
  sender. Contacts can be remarked, removed, and blocked.
- Message actions: copy, forward to a contact or channel, save, delete, and retry a failed send.
- Local history in an embedded database, so the app opens instantly and received messages stay
  readable offline.

### Attachments

- Photos, files, and voice messages. Small payloads travel inline inside the encrypted message;
  larger ones go to Ion Store and are referenced by content id.
- Voice messages recorded as Opus/Ogg with a press-and-hold composer (slide to cancel, swipe to
  lock) and inline playback. Requires Android 10 or later.
- Every Ion Store object is encrypted with a fresh one-time key before it leaves the device; the key
  travels inside the end-to-end encrypted message and never reaches the server.
- Full-screen image viewer and share-out to other apps.

### Identity and devices

- Three ways to get an account, all keeping the private key on the device: permissionless creation
  gated by a proof-of-work challenge, OAuth sign-in (Google, GitHub) where the operator requires it,
  or importing an existing identity key by QR scan or paste.
- Multi-device pairing by QR with approval from an existing device, a live session list, remote
  session revocation, and device deregistration.
- Multiple accounts on one phone, each Boson identity in its own isolated profile. Signing out ends
  the session without destroying local data.
- Profile and avatar hosted by the super node's Director, plus an optional passphrase gating
  sensitive actions such as adding a device or revealing the identity key.

### Application

- Material 3 interface with light, dark, and dynamic color.
- English and Simplified Chinese.
- Foreground service keeping the messaging connection alive, with local notifications for messages
  and friend requests; previews can be suppressed.
- Connection-state banner that distinguishes a recoverable reconnect from a terminal failure, such
  as an exceeded session quota, and offers the next step.
- QR codes for your own id, for device pairing, and for the super node address.

### Security

- Message payloads encrypted with Curve25519 authenticated public-key encryption, keyed from the
  participants' Boson identities; channel messages encrypted to a rotatable channel session key.
- Attachments encrypted separately with a random one-time XChaCha20-Poly1305 key per upload.
- Super nodes are authenticated by pinning their Boson node identity, so a self-signed operator
  certificate is verified with no certificate authority involved. Directors behind a public CA
  certificate work too.
- No passwords anywhere: service-layer authentication uses a token signed by the device key.
- No presence, no typing indicators, and no read receipts, by design - all three leak behavioural
  metadata to anyone observing the relay.

### Known issues

- Voice recording and saving media to the gallery need Android 10 or later; dynamic color needs
  Android 12 or later.
