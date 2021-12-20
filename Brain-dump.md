Goals/why
- Excellent performance (e.g., server-sent events, tiny library sizes)
- Unbloated feature set
- OSS first and foremost

---

Flags
- On/off
- Percentage rollouts (X% true, Y% false)
  - Consistent random seed
- Rulesets (e.g., regexp)
- Archived flags (final value + warn upon usage)
- Local flags

Client config
- URL
- API key

User config
- Unique key (required) OR anonymous (uses device-specific key) // migration in-between?
- Email
- Name
- Language
- Custom key/value

SDKs:
- Frontend (remote evaluation)
- Backend (local evaluation

Flag update propagation (configurable, e.g., only polling, or no foreground updates)
- Client-side SDKs
  - Server-sent events in foreground
  - Polling in background
  - Usage analytics on demand
- Server-side SDKs
  - Usage analytics on demand
    
Rulesets in functions (excel style)
  - Use values for args
  - Use other flags for args
  - 1 (true) / 0 (false) / 0.X (gradual rollout)

Later
- Dockerized server
- Matcher for IPs/masks
- Expected lifetime to warn when stale (7 for ops, 30 for release, or custom ([ref](https://martinfowler.com/articles/feature-toggles.html#CategoriesOfToggles)) ([example](https://docs.getunleash.io/advanced/feature_toggle_types))
- Analytics (# of requests + basic request data)
- Scheduled flags (date + time), can probably be done with function (e.g., `=gte(now(), date("2021-12-12"))`) but needs UI affordance

Maybe later?
- API versioning on the client
- Environments and/or features to group flaggs
- Private key/values (used for evaluation, but discarded from analytics)
- Test mode that crashes if flags are not explicitly set
- Test annotation that re-runs tests with flag changes
- Review workflow for setting up new flags
- Integrations?

---

Android SDK (frontend) for inspiration:
- https://launchdarkly.github.io/android-client-sdk/com/launchdarkly/sdk/android/package-summary.html
- https://docs.getunleash.io/sdks/android_proxy_sdk

Python SDK (backend) for inspiration:
- https://launchdarkly-python-sdk.readthedocs.io/en/latest/
- https://docs.getunleash.io/sdks/python_sdk
