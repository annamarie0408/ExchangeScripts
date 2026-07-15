# How-To: Fix Missing Sent Items for Shared Mailbox "Send As" Emails (Microsoft 365)

## Summary

Messages sent "as" a shared mailbox using the **Send As** permission don't appear in that mailbox's **Sent Items** folder. They're instead saved only to the individual sender's personal Sent Items.

## Environment

- Platform: Microsoft 365 / Exchange Online
- Mailbox type: Shared mailbox
- Affected permission type: Send As (delegated, not accessed via full mailbox login)

## Steps to Reproduce

1. A user sends an email from their own Outlook/OWA session, entering the shared mailbox's address in the **From** field (Send As), without opening/switching into the shared mailbox itself.
2. Email sends successfully and recipient sees it as coming from the shared mailbox.
3. Check the shared mailbox's Sent Items folder — the message is **not** present.
4. Check the sender's own personal Sent Items folder — the message **is** present there.

## Root Cause

By default, Exchange Online does not copy Send As (or Send on Behalf) messages into a shared mailbox's own Sent Items folder. This behavior is controlled per-mailbox by two settings that default to `$false`:

- `MessageCopyForSentAsEnabled`
- `MessageCopyForSendOnBehalfEnabled`

Confirmed via:
```powershell
Get-Mailbox -Identity "sharedmailbox@yourdomain.com" | Select MessageCopyForSentAsEnabled, MessageCopyForSendOnBehalfEnabled
```
Both returned `False`.

### Note on inconsistent test results
A manual test email sent by directly opening/switching into the shared mailbox (via OWA "Open another mailbox" or as a full-access account added in Outlook) **does** show up correctly in the shared mailbox's Sent Items — regardless of the settings above. This is expected: sending from within the mailbox itself is a different code path than delegated Send As from a personal account, and is not governed by `MessageCopyForSentAsEnabled`.

This means the true test case must replicate the affected user's actual sending method (address typed/selected in the From field from their own mailbox), not an admin sending from inside the shared mailbox directly.

## Fix

Run in Exchange Online PowerShell:

```powershell
Connect-ExchangeOnline

Set-Mailbox -Identity "sharedmailbox@yourdomain.com" -MessageCopyForSentAsEnabled $true
Set-Mailbox -Identity "sharedmailbox@yourdomain.com" -MessageCopyForSendOnBehalfEnabled $true
```

Verify:
```powershell
Get-Mailbox -Identity "sharedmailbox@yourdomain.com" | Select MessageCopyForSentAsEnabled, MessageCopyForSendOnBehalfEnabled
```
Both should return `True`.

## Limitations / Things to Communicate to Users

- **Not retroactive** — previously sent messages will not appear after enabling; only mail sent after the change is copied.
- **Propagation delay** — allow 30–60 minutes (sometimes longer) for the change to take effect.
- **Client refresh required** — users may need to restart Outlook or force a sync for the shared mailbox's Sent Items to reflect changes.
- **Historical mail** — if older sent messages are needed, they currently only exist in the individual sender's personal Sent Items folder.

## Action Items

- [ ] Run `Set-Mailbox` commands above for the affected shared mailbox
- [ ] Confirm settings via `Get-Mailbox`
- [ ] Re-test using the actual affected user's sending method (Send As from personal account, not from inside the shared mailbox)
- [ ] Notify affected users of propagation delay and client refresh requirement
- [ ] Document that historical sent mail is only in individual users' personal Sent Items
