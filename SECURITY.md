# Security

## Reporting a vulnerability

Do not open a public issue for a security problem. Report it privately through GitHub: on this repository, **Security** › **Report a vulnerability**. You will get an answer, and a fix is made before the problem is disclosed.

A problem in tug's code (porter, stratus, chell, ARGUS) is reported the same way on the [mise](https://github.com/HARBOR-Medical-AI/mise) repository.

## What tug is designed to keep

- tug listens on the machine it runs on and never on a public address. Reaching it from elsewhere is done with SSH port forwarding, under your SSH key.
- tug's login is the ground's own credential: being the local user who started it, an SSH key, or a cloud API key. A ChRIS account, ChRIS token, or porter session never reaches tug.
- The one-time token tug opens the browser with is exchanged for an HttpOnly cookie on first use and is not kept in the address.
- A ChRIS tug deploys has no shared default password and no self-service sign-up.

A way around any of these is a vulnerability; please report it.
