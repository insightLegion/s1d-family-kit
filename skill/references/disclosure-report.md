# Vulnerability / exposure disclosure — <host>

Template for a responsible-disclosure report to CERT-In and the site owner. Fill every field. **No raw personal data.** Describe
the exposed data class; if a proof sample is unavoidable, redact it (mask PAN, phone, name, account numbers). Send privately;
do not publish until the owner has had time to fix it.

## Summary
- **Reporter:** S1D Labs (public-records research). Contact: <trideep's contact, if trideep agrees to give one>.
- **Site / system:** <host, e.g. example.gov.in> — <the department or body that runs it, if known>.
- **Date and time observed (IST):** <YYYY-MM-DD HH:MM>.
- **Weakness type:** <e.g. unauthenticated access to personal data / IDOR / open directory listing / exposed backup / secret in page / broken access control>.
- **Severity (your estimate):** <low / medium / high / critical> — <one line why>.
- **How it was found:** during authorized collection of public records; no active scanning or exploitation.

## What is exposed
- **Data class:** <describe, do not paste — e.g. "citizens' names, PAN and mobile numbers in a tender bidder list returned without a login">.
- **Rough scale, if visible without enumerating:** <e.g. "the endpoint accepts a sequential id; at least one other id returns a different person's record">. Do **not** enumerate to measure scale.
- **Why it matters:** <one or two lines; the DPDP Act and the harm to the people whose data is exposed>.

## Minimal steps to reproduce
1. <step>
2. <step>
3. <what is seen — describe the field names / the class of data, not the values>

- **Proof attached:** <none / one redacted screenshot or response with all personal data masked, stored at restricted/<family>/<file>>.
- **No data retained:** confirm that the exposed records were not downloaded or stored beyond the single redacted proof.

## Recommended fix
- <e.g. require authentication on the endpoint; stop returning PAN/mobile in the public response; make ids non-guessable; remove the backup; rotate the leaked key>.

## Handling
- Sent to: CERT-In (incident@cert-in.org.in / cert-in.org.in form) on <date>; site contact <email/dept> on <date>.
- Not published; owner given time to fix (team doc 08).
- trideep informed; Sarthak informed: <yes/no — the box shares the team public IP>.
