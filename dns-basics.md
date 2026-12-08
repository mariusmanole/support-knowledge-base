# DNS and nameserver issues

**Symptom:** a website does not load, shows the wrong site, email stops
working after a change, or the customer says "I changed something and
nothing happens".

## The idea in one minute

DNS is the phone book of the internet: it translates a domain name
(example.com) into the IP address of the server that hosts it.

- **Nameservers** decide which DNS server is in charge of the domain. They
  are set at the registrar.
- **DNS records** are the entries inside that server. The records only count
  if the domain actually uses that server's nameservers.

## Common record types

| Record | What it does |
|---|---|
| A | Points a name to an IPv4 address (the website) |
| AAAA | Points a name to an IPv6 address |
| CNAME | Makes a name an alias of another name (for example www) |
| MX | Says which servers receive email for the domain |
| TXT | Free text, used for SPF, DKIM, domain verification |
| NS | Lists the nameservers of the domain |

## Common problems and fixes

| Problem | Likely cause | What to check |
|---|---|---|
| Site not loading after a change | DNS not propagated yet | TTL of the record, wait and retest |
| Records edited but nothing changes | Records edited in the wrong place (the domain uses other nameservers) | Which nameservers the domain actually uses |
| Wrong site appears | Old A record or cached DNS | A record value, flush local DNS cache |
| Email stopped working | MX records missing or changed | MX records, priority values |
| "Domain not found" | Domain expired or on hold | Domain status at the registrar |
| www works, root domain does not (or the opposite) | Missing A or CNAME record | Both example.com and www.example.com |

## How to check

- `dig example.com` shows the A record
- `dig NS example.com` shows the nameservers
- `dig MX example.com` shows the mail servers
- `dig example.com @8.8.8.8` queries a specific DNS server, useful to
  compare with what your own machine sees
- Online tools can show the records from several locations at once

## Tips

- Before any change, write down the current records in the ticket
- Lower the TTL a few hours before a planned migration, so changes spread faster
- Remember: nameserver changes can take up to 24-48 hours to be seen everywhere
- Do not delete records you do not recognize without asking; they may be
  used for email or verification
