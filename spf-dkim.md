# SPF and DKIM explained simply

**Symptom:** emails sent from a domain go to spam, get rejected, or the
customer is told that "SPF" or "DKIM" is failing.

## The idea in one minute

When you send an email, the receiving server wants to know: is this message
really from this domain? SPF and DKIM are two ways of proving it.

- **SPF** is a list, published in DNS, of the servers allowed to send email
  for your domain. The receiving server checks if the sender is on the list.
- **DKIM** is a digital signature added to every message. The receiving
  server checks the signature against a public key published in DNS.
- **DMARC** (a bonus) tells receiving servers what to do when SPF or DKIM
  fail: nothing, quarantine, or reject.

## What the records look like

**SPF** is a TXT record on the main domain:

    v=spf1 include:_spf.example.com ip4:203.0.113.10 ~all

- `include:` allows the servers of another provider (for example a mail service)
- `ip4:` allows a specific IP address
- `~all` means "soft fail" for everything else, `-all` means "reject"

**DKIM** is a TXT record on a selector subdomain:

    selector1._domainkey.example.com  TXT  "v=DKIM1; k=rsa; p=MIGfMA0G..."

The selector name (`selector1`) is given by the email provider.

## Common problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| SPF fails | The sending server is not in the record | Add the provider's `include:` or the IP |
| "Too many DNS lookups" | SPF allows a maximum of 10 lookups | Remove unused includes |
| Two SPF records | Only one SPF record per domain is allowed | Merge them into one |
| DKIM fails | Record missing, wrong selector, or key copied badly | Compare the record in DNS with what the provider gave |
| Changes have no effect | DNS has not propagated yet | Wait for the TTL to expire, then test again |

## How to check

- Look at `spf=`, `dkim=` and `dmarc=` in the email headers
- Query the records with `dig TXT example.com` and
  `dig TXT selector1._domainkey.example.com`
- Send a test message to a free mail-testing tool and read the report

## Tips

- Never edit the DKIM key by hand; copy it exactly as given
- Make one change at a time and test after each
- Note the old record in the ticket before changing it, so you can go back
