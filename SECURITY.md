# Security policy

## Supported versions

Only the latest release gets security fixes. Kubeport is below 1.0: update to the newest version before
reporting a problem.

## Reporting a vulnerability

**Do not open a public issue.** Report it privately through GitHub:
<https://github.com/kubeli-lab/Kubeport/security/advisories/new>

Include what you did, what you expected, what happened, the Kubeport version (the release you installed) and
your macOS version. A proof of concept helps. Do not send a real kubeconfig, token or certificate: a redacted
value is enough.

This is a small project run in spare time. You can expect an answer within a few days, a fix or a decision
within a few weeks, and credit in the release notes unless you prefer not to be named. Please give us the time
to ship a fix before you publish.

## What matters most here

Kubeport opens the same kind of tunnel as `kubectl port-forward` and reads your kubeconfig. These are the areas
where a report is most useful (see the Security section of the [README](README.md) for the design):

- **Who can use a forwarded port.** A connection from another account on the Mac, or from root, must be closed
  at once, and an Active Forward must keep its local port so no other process can take it.
- **Secrets.** Nothing from a kubeconfig `exec` plugin (arguments, environment, output) may reach the UI, a log
  or a crash report: only its exit status.

## Known limits, not vulnerabilities

- The app is not signed with an Apple Developer ID yet: macOS asks you to allow it after each install or
  update (see the README).
- A web page open in your browser can reach `localhost` ports through DNS rebinding, as with
  `kubectl port-forward`. A forwarded HTTP service should check the `Host` header and require authentication.
- Anyone who can read your home directory can read your kubeconfig and the Kubeport config.
