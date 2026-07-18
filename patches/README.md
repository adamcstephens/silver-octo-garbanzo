# Patches

Custom patches applied on top of upstream projects
([Vikunja](https://github.com/go-vikunja/vikunja) and
[Forgejo](https://codeberg.org/forgejo/forgejo)).

## `vikunja-oidc-auto-redirect-to-provider.patch`

Upstream: [Vikunja](https://github.com/go-vikunja/vikunja)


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

## `forgejo-login-auto-redirect-oidc.patch`

Upstream: [Forgejo](https://codeberg.org/forgejo/forgejo)

Makes `/user/login` redirect straight to the configured OAuth2/OIDC provider
instead of rendering the login page, so users don't have to click the provider
button. When several providers are active the first one is used.

- **Default:** with at least one OAuth2/OIDC provider active, `/user/login`
  redirects to it.
- **Opt out:** append `?autologin=false` to `/user/login` to render the regular
  login form (including internal/password sign-in).

To avoid a redirect loop, OAuth2 callback failures bounce back to
`/user/login?autologin=false`, so the error is shown on the login form rather
than immediately re-triggering the auto-redirect.

Files touched: `routers/web/auth/auth.go`, `routers/web/auth/oauth.go`
(plus tests in `routers/web/auth/auth_test.go` and
`tests/integration/oauth_test.go`).

The patch is a `git format-patch` export; apply it from the Forgejo repo root
with:

```sh
git am /path/to/patches/forgejo-login-auto-redirect-oidc.patch
```
