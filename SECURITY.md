# Security policy

## Report a vulnerability

Please do not report security problems in public issues or Discussions.

Use **[Report a vulnerability](https://github.com/vdailyapp/workspace-hub/security/advisories/new)** on the
Security tab of this repository. Include the hub version, your OS, how the hub was exposed (loopback only or LAN),
and the steps to reproduce.

You will get a reply within 7 days. Once a fix is released, the advisory is published with credit to you unless you
ask otherwise.

## Supported versions

Only the latest release gets security fixes.

## Scope

Workspace Hub is meant to run on your own machine. It listens on `127.0.0.1` by default and every page needs the
login token. Binding it to `0.0.0.0` makes it reachable from your network: keep the token private when you do.
