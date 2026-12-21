---
title: "PROXmobil3 Event Check-In & NFC Passports — High-Level Overview"
---

**Last Updated:** December 15, 2026<br>**Scope:** Purdue Hackers (`cms`, `events`, `id`, and new `ph-pm3-checkin` PROXmobil3 daemon)<br>**Companion Document:** *PROXmobil3 Event Check-In — Full Technical Implementation Plan*
Source: [Google Doc](https://docs.google.com/document/d/1fV44_eKsiWn0-b7ybal4AgVixtDr7CIVS3oQbqoek/edit)
## Executive Summary
We can turn the surplus **INIT PROXmobil3** transit validator into Purdue Hackers' permanent Hack Night & event door check-in terminal — supporting **Google Wallet passes, Apple Wallet passes, emailed QR codes, and physical Purdue Hackers NFC Passports**.
Auditing `cms`, `events`, and `id` revealed two critical realities that shape the design:
1. **Payload CMS (****`cms`****) does not track check-in or NFC IDs yet.** The `rsvps` collection currently stores only registration and cancellation state (`email`, `name`, `event`, `cancelToken`, `cancelled`, `cancelledAt`, series/reminder flags). Neither `events` nor `cms` generates a per-attendee check-in token — right now, both Google Wallet and Apple Wallet passes only encode the public event page URL in their QR code.
2. **Purdue Hackers already has physical NFC Passport infrastructure (****`id`**** & ****`door-opener`****).** Both **v1 NTAG21x Passports** and **v2 NTAG 424 DNA Passports** (with SUN/SDM AES-encrypted payloads and CMAC replay protection) are already issued and stored in `id.purduehackers.com`. Because the PROXmobil3's FEIG cVEND reader supports both NTAG page reads (`0xD4`) and ISO 14443-4 APDUs (`0xB4`), **attendees can tap their physical Purdue Hackers Passport right at the door without waiting on Google or Apple NFC approvals**.
## What the Door Experience Looks Like
When an attendee walks up to Hack Night or a workshop:
1. **Phone Wallet / Email QR (Works for every iOS & Android attendee):** They hold their Google Wallet pass, Apple Wallet pass, or confirmation QR code 5–8 inches in front of the PROXmobil3's built-in **CodeCorp CR8222** 2D scanner.
2. **Physical Purdue Hackers Passport (True Tap-to-Check-In):** Members who own a physical Purdue Hackers Passport tap it on the lower **FEIG cVEND** NFC pad — just like tapping an ORCA card on a transit validator. If they didn't RSVP beforehand, tapping their Passport can automatically create a `walkIn` check-in record under their verified Purdue Hackers ID name and email.
3. **Instant Validator Feedback:**
	- **Green LEDs + chime + 5" screen greeting:** `"Welcome, <Name>!"` (or `"Passport #<id> Checked In"`).
	- **Amber LED + double chime:** `"Already checked in at 7:14 PM"` (idempotent — repeat scans never error out or double-count).
	- **Red LED + buzz:** `"Cancelled RSVP"` or `"Invalid / unreadable pass"`.
4. **Offline Resilience:** The PROXmobil3 pre-syncs the active event's RSVP list into a local SQLite database. If venue Wi-Fi or Ethernet drops mid-event, QR check-ins continue locally in under 50 ms and flush back to Payload CMS automatically upon reconnect.
## System Architecture
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/0dc181f3-b6ed-8156-acb6-000345374ef5/8520558b-007e-480b-a53a-b810a4566c27/system_architecture.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46624YD7XFX%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T180253Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFIaCXVzLXdlc3QtMiJIMEYCIQDly6bYxmvJuSRsZIHX1W%2B6W0%2BfZJlXkzIAvtPyGlLnIwIhAPbs%2FOKYodFGiG5IeLIXeV5KSEek1yNpMgSLcEpiclEvKo4ECBoQABoMNjM3NDIzMTgzODA1IgwW8YPaTadnwkbY4wgq6wNvbSaxxEEJFz36%2FKPpuEWYg5mr8ofb34Bdc8BoOje2007xVOEkw9gSSHaxJlL9LU9aLZXYkdKoaIAGoK6EEFQV9K48FbfKhJXzD2%2B%2BPfBlFQU8HR1wt4X1lUZMe0AgFH7e8MP7xVeAY0ZRpr08Q9go46tJ8uBsc90J%2Fe9ovCW%2BGg4km%2BCSZzPTUUszjJF%2FSYc2%2Fnb4CSckjC1R4OWc4xgWs98rUMokPiVyFdq0MymcgEKRzFH%2BwB7YF8jOjihvdyEqZpRHxrjTBrQE7xChwTNbPFeJZ0YrWbYTM%2FiqbQvuqq1Msk8oVTSsSQVXZ9qXatFDYTj8tUblkrFKgxWHaEXQRnTZXuj5jrGmJuSafjwcUwFblgPpVOs0IEwD8rde5TlJWN38OaEp1X%2B97Iwzscib5HzJienbPbWwo1W41kAA4cY18hAXO6OVoZoeArSaEOnqM%2BZw4uLVQGNPDFiIytci6dcyy1xFSMiUn9ufAvbXhWGsJT1X6PPZzeNhUeXW%2BGR6pCFZxLB1rKkt%2FPh28%2FGc1IXMgSqxjSbEKicZtuUR6YYfEmAT8USVC4%2BC8PkwifVmTj1ZBWr8HXwI970%2FaaW0Y3WuxJMgJqDjh5SsH%2BUUsE5qSLJP414hryGpCPeJJ4V%2FbRoXmhPYY1nsAjD9y6XZBjqVAQ8MGrjvCZ%2FRvvblZosOF0W1k30CjU%2FvH6xhMGMtGyuUakZ3jdOMPrVtUs1p%2FrDmluLhxLY6Rko90drTQN3MQOiq8Vj1k043mLs1b4xt9yfkdbDl4EgLt9LX42g3MCxM356okyCeewGYfyCQO8kimB7Bw%2FdxLsa7czdD3nd%2FpK2mFj3ikNtaHaEU%2BRKYNQO8QDrftLca&X-Amz-Signature=f362976c61a06099998393ef56203c886a6e2f6a5d9150e2a31b871cadaadbfd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a03ae6f345ad617d&x-notion-source=api#notion_record=block.43d181f3-b6ed-81f2-8a93-c719dd34e7f3.0dc181f3-b6ed-8156-acb6-000345374ef5)
*The diagram below shows how the PROXmobil3 hardware unit connects to Payload CMS (**`cms.purduehackers.com`**), Purdue Hackers ID (**`id.purduehackers.com`**), and the Events site (**`events.purduehackers.com`**).*
## Phased Implementation Roadmap
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/0dc181f3-b6ed-8156-acb6-000345374ef5/19473361-5cb1-4d63-bb91-c4ed7f2e32d6/4_phase_implementation_roadmap.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46624YD7XFX%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T180253Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFIaCXVzLXdlc3QtMiJIMEYCIQDly6bYxmvJuSRsZIHX1W%2B6W0%2BfZJlXkzIAvtPyGlLnIwIhAPbs%2FOKYodFGiG5IeLIXeV5KSEek1yNpMgSLcEpiclEvKo4ECBoQABoMNjM3NDIzMTgzODA1IgwW8YPaTadnwkbY4wgq6wNvbSaxxEEJFz36%2FKPpuEWYg5mr8ofb34Bdc8BoOje2007xVOEkw9gSSHaxJlL9LU9aLZXYkdKoaIAGoK6EEFQV9K48FbfKhJXzD2%2B%2BPfBlFQU8HR1wt4X1lUZMe0AgFH7e8MP7xVeAY0ZRpr08Q9go46tJ8uBsc90J%2Fe9ovCW%2BGg4km%2BCSZzPTUUszjJF%2FSYc2%2Fnb4CSckjC1R4OWc4xgWs98rUMokPiVyFdq0MymcgEKRzFH%2BwB7YF8jOjihvdyEqZpRHxrjTBrQE7xChwTNbPFeJZ0YrWbYTM%2FiqbQvuqq1Msk8oVTSsSQVXZ9qXatFDYTj8tUblkrFKgxWHaEXQRnTZXuj5jrGmJuSafjwcUwFblgPpVOs0IEwD8rde5TlJWN38OaEp1X%2B97Iwzscib5HzJienbPbWwo1W41kAA4cY18hAXO6OVoZoeArSaEOnqM%2BZw4uLVQGNPDFiIytci6dcyy1xFSMiUn9ufAvbXhWGsJT1X6PPZzeNhUeXW%2BGR6pCFZxLB1rKkt%2FPh28%2FGc1IXMgSqxjSbEKicZtuUR6YYfEmAT8USVC4%2BC8PkwifVmTj1ZBWr8HXwI970%2FaaW0Y3WuxJMgJqDjh5SsH%2BUUsE5qSLJP414hryGpCPeJJ4V%2FbRoXmhPYY1nsAjD9y6XZBjqVAQ8MGrjvCZ%2FRvvblZosOF0W1k30CjU%2FvH6xhMGMtGyuUakZ3jdOMPrVtUs1p%2FrDmluLhxLY6Rko90drTQN3MQOiq8Vj1k043mLs1b4xt9yfkdbDl4EgLt9LX42g3MCxM356okyCeewGYfyCQO8kimB7Bw%2FdxLsa7czdD3nd%2FpK2mFj3ikNtaHaEU%2BRKYNQO8QDrftLca&X-Amz-Signature=da0931febf620d8e92ff2a01cbe9d4a03df7e63295c9c3d2e7bb7fae13b2b197&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f359117bb9f7ba39&x-notion-source=api#notion_record=block.43d181f3-b6ed-8118-b759-df7def9a8e38.0dc181f3-b6ed-8156-acb6-000345374ef5)
We split the rollout into four phases so Purdue Hackers gets a working QR check-in validator immediately, layers physical Passport NFC right after, and keeps Google Wallet Smart Tap cleanly isolated as an R&D track.
<table header-row="true">
<tr>
<td>Phase</td>
<td>Scope & Repos</td>
<td>What Unlocks for Attendees</td>
<td>External Dependencies</td>
</tr>
<tr>
<td>**Phase 1: Tokens & CMS API**</td>
<td>`cms` and `events` (`feat/google-wallet`)</td>
<td>Every new RSVP gets a `checkinToken`; Google & Apple Wallet QR codes encode `phc1:<token>` instead of a generic URL</td>
<td>None</td>
</tr>
<tr>
<td>**Phase 2: PM3 QR Validator MVP**</td>
<td>New `ph-pm3-checkin` Rust ARMv7 daemon</td>
<td>Day-1 door check-in off Google Wallet, Apple Wallet, and emailed QR codes via CR8222, `/dev/fb0`, LEDs, and ALSA</td>
<td>PROXmobil3 hardware + PROXdongl3</td>
</tr>
<tr>
<td>**Phase 3: PH Passport NFC**</td>
<td>`id` and `ph-pm3-checkin`</td>
<td>Tap physical v1 (`NTAG21x`) or v2 (`NTAG 424 DNA` SUN) Purdue Hackers Passports on cVEND NFC, including walk-in check-ins</td>
<td>PROXmobil3 hardware</td>
</tr>
<tr>
<td>**Phase 4: Google Smart Tap R&D**</td>
<td>`events` and Google Pay Console + `ph-pm3-checkin`</td>
<td>Tap Android phones via NFC without opening the QR code (stretch goal)</td>
<td>Google Smart Tap partner approval + cVEND `APDUProx` bench verification</td>
</tr>
</table>
## Security & Privacy Design
- **Separate ****`checkinToken`**** from ****`cancelToken`****:** `cancelToken` stays strictly restricted (`editor` and `events_website` only) so scanning someone's Wallet QR code at a door terminal can never cancel their RSVP.
- **Least-privilege terminal role (****`checkin_terminal`****):** Each PROXmobil3 gets its own revocable Payload `ServiceAccount` API key that can read active events and invoke `POST /api/rsvps/checkin`, without admin/editor privileges or `cancelToken` visibility.
- **Cryptographic anti-clone NFC:** v2 Passports are verified server-side by `id.purduehackers.com` using AES decryption, CMAC verification, and monotonic `readCounter` checks — the PROXmobil3 never stores Purdue Hackers' master NTAG 424 keys locally.
## Reality Check: Google Wallet Smart Tap & Apple Wallet NFC
- **Google Wallet Smart Tap:** Your `GenericClass` / `GenericObject` pass template already supports `enableSmartTap`, `redemptionIssuers`, and `smartTapRedemptionValue`. However, Google restricts `smartTapMerchantData` (Collector ID + ECDSA keys) to approved Smart Tap partners (returning `403` otherwise) and expects certified terminals. Once your PROXmobil3 arrives, Phase 4 tests whether the cVEND's `0xB4` `APDUProx` command forwards `SELECT OSE.VAS.01` cleanly to Android while pursuing Google partner enablement in parallel.
- **Apple Wallet NFC (Apple VAS):** Apple requires proprietary Enhanced Contactless Polling (ECP) frames during RF polling plus an Apple NFC Pass Type ID entitlement. Because cVEND's IPP firmware does not expose Apple ECP framing, Apple Wallet passes will use QR codes (CR8222) while iPhone users with physical Passports can tap their Passport card instead.
## Open Decisions for Organizers
1. **Walk-in policy:** Should tapping an un-RSVP'd Purdue Hackers Passport (or scanning an un-RSVP'd user) auto-create a `walkIn: true` RSVP in Payload CMS for Hack Night, or only for selected events?
2. **Deployment & networking:** Will the PROXmobil3 run at Hack Night over wired Ethernet (via Kevin Wallace's passive 24V PoE PROXdongl3) or a small USB Wi-Fi / travel router?
3. **Live dashboard visibility:** Should `hack-night` / organizer dashboards read `checkedIn` counts from CMS in real time during events?
4. **Google Smart Tap application:** Should we submit a Smart Tap enablement request in the Google Pay & Wallet Console now so it is ready if the cVEND `0xB4` bench test succeeds?