# Day 6: Credential Stuffing Attack on Domino's Accounts

- **Incident date:** Reported in October 2026
- **Target:** Domino's Pizza customer accounts
- **Attack type:** Password attack (credential stuffing)

## Case Summary
1. **Who was attacked:** Domino's customers.
2. **What was accessed:** A very small number of customer accounts. Domino's said no financial information was accessed.
3. **How attackers got in:** They used email and password combinations stolen from other online accounts.
4. **What problem it could cause:** Criminals could use account details for convincing scam emails or messages.
5. **What we still don't know:** The exact number of affected accounts and who carried out the attack.

## Detect
These are general methods.
1. **Login monitoring:** alert on many failed logins.
2. **Unusual access:** watch for logins from new devices or places.

## Prevent
These are general controls.
1. **Unique passwords:** never reuse a password across websites.
2. **MFA:** add a second check at login.
3. **Rate limiting:** restrict repeated login attempts.

## My Learning
Today I learned that credential stuffing uses passwords leaked from one website to log in to another. A company's own systems may not be breached, but accounts can still be accessed if people reuse passwords. Using a unique password for each account and turning on MFA can reduce this risk.

## Source
[Malwarebytes: Domino's credential stuffing](https://www.malwarebytes.com/blog/news/2026/10/dominos-customers-targeted-in-credential-stuffing-attacks)
