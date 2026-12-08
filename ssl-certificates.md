# SSL certificates: issuing, renewing and common failures

**Symptom:** the browser shows "Your connection is not private", a padlock
warning, or the customer says their site suddenly became "not secure".

## The idea in one minute

An SSL/TLS certificate encrypts the connection between the visitor and the
website, and proves that the site really belongs to the domain. It has an
expiration date, so it must be renewed regularly.

- **Free certificates** (for example Let's Encrypt, or AutoSSL in cPanel)
  are issued and renewed automatically, usually every 90 days.
- **Paid certificates** are bought from a provider and usually last up to
  a year. They need to be renewed and installed manually.

## How a certificate is issued (paid certificates)

1. A **CSR** (Certificate Signing Request) is generated on the server or in
   the control panel. It contains the domain name and the public key.
2. The CSR is submitted to the certificate provider.
3. The provider **validates** the domain (by email, a DNS record, or a file
   on the website).
4. The provider issues the certificate, which is then **installed** on the
   server together with the private key and the intermediate certificates.

## Common problems and fixes

| Problem | Likely cause | What to check |
|---|---|---|
| "Certificate expired" | Renewal failed or was forgotten | Expiration date, renewal logs |
| AutoSSL fails to issue or renew | The domain does not point to this server, or a redirect blocks validation | A record of the domain, .htaccess rules, firewall |
| "Name mismatch" error | The certificate was issued for a different domain (for example without www) | Domains listed in the certificate |
| Padlock missing, "mixed content" | The page loads images or scripts over http | Update the links to https |
| Works in one browser but not another | Missing intermediate certificate | Install the full certificate chain |
| Certificate installed but old one still shows | Cache, or installed on the wrong IP/site | Test from another network, check the vhost |

## How to check

- Click the padlock in the browser and view the certificate details
- `openssl s_client -connect example.com:443 -servername example.com`
  shows the certificate chain
- `echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates`
  shows the start and expiration dates
- Online SSL testers give a full report, including chain problems

## Tips

- Check that the domain points to the right server before troubleshooting AutoSSL
- Never share the private key by email or in a ticket
- Set a reminder a few weeks before expiration for paid certificates
- After installing, test the site with and without www
