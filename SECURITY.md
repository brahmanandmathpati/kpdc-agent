# Security policy

This is a learning project with synthetic data. It is not meant for production use. Only the latest version is maintained.

## Report a problem

Please do not open a public issue for a security problem. On the GitHub repository, open the **Security** tab and choose
**Report a vulnerability**. Say what happens, how to repeat it, and which file is involved. Never include a real API key.

## Protections in place

- **Secrets:** API keys and the access code are read from environment variables or `.env`, which `.gitignore` and `.dockerignore` both exclude.
- **Access code:** when `ACCESS_CODE` is set, planning and approving both require it.
- **Spending:** with a real model, the app accepts at most `MAX_PLANS_PER_MINUTE` plans a minute (4 by default).
- **Input:** substation, rating, deadline and budget are checked on the server.
- **Agents:** each agent holds only the tools its job needs, and none of them can reserve or order.
- **Approval:** code checks every plan against the records, and the executor acts only after a person approves.
- **Browser:** responses forbid framing by other sites and content-type guessing.
- **Container:** the app does not run as root.

## Known limits

- One access code is shared by everybody. There are no user accounts.
- Wrong access codes are not limited, so use a long random code. Use only plain letters and digits: accented letters do not work.
- The app itself speaks plain HTTP. Put HTTPS in front of it before exposing it to the internet, or the access code can be read on the way.
- Without `ACCESS_CODE`, anyone who can reach the app can run the team and spend your model credit.
- Plans are kept in memory and are lost on a restart.

## If a key leaks

Revoke it in the provider's console first, then create a new one and update `.env`. Deleting the file or the commit is not enough.
