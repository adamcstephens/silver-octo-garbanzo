# Patches

Custom patches applied on top of upstream [Vikunja](https://github.com/go-vikunja/vikunja).

## `oidc-auto-redirect-to-provider.patch`

Makes the `/login` route automatically redirect to the OIDC provider by default
when exactly one provider is configured, instead of only doing so when local and
LDAP auth are both disabled.

- **Default:** with a single OIDC provider, `/login` redirects straight to it.
- **Opt out:** append `?redirectToProvider=false` (or `?autologin=false`) to
  `/login` to show the regular Vikunja login page. `=0` is also accepted.

The existing safeguards are preserved: an already-authenticated user still goes
to the homepage, and the redirect is skipped immediately after an explicit
logout so the user isn't bounced straight back to the provider.

Base commit: `45fada10d624bfed8ffc600b6213ceda7c5a4ef4`
File touched: `frontend/src/views/user/Login.vue`

Apply from the Vikunja repo root:

```sh
git apply /path/to/patches/oidc-auto-redirect-to-provider.patch
```
