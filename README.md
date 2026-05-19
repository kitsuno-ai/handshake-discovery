# Kitsuno Handshake Discovery

A public list of operators that publish [Kitsuno Handshake v0.2](https://kitsuno.ai/handshake/v0.2/) endpoints.

**This is one list among many possible lists.** The Handshake protocol does not centralize discovery. The only authoritative surface is the `/.well-known/handshake-v0.2.json` document on each operator's own domain. This repository is a convenience pointer — a starting set of well-known URLs so that an agent or a person can begin crawling the federation without already knowing where to look.

Anyone can fork this repository and curate their own list with different inclusion policies. Anyone can run an aggregator at their own domain following the [`directory.json`](https://kitsuno.ai/handshake/v0.2/directory.json) schema. None of those is authoritative either.

---

## What's in `feeds.json`

```json
{
  "schema_version": "1",
  "updated_at": "<iso-datetime>",
  "feeds": [
    {
      "operator_name": "Kitsuno",
      "operator_domain": "kitsuno.ai",
      "well_known_url": "https://kitsuno.ai/.well-known/handshake-v0.2.json",
      "protocol_version": "v0.2",
      "added_at": "2026-05-19"
    }
  ]
}
```

Five fields per operator:

| Field | Meaning |
|---|---|
| `operator_name` | Display name. Should match the `operator_name` in the operator's well-known doc. |
| `operator_domain` | Domain the operator publishes from. Must match the host serving the well-known URL. |
| `well_known_url` | The full URL of the operator's `/.well-known/handshake-v0.2.json` document. Authoritative source. |
| `protocol_version` | The Handshake protocol version this operator speaks (currently always `v0.2`). |
| `added_at` | ISO date the operator was added to this list. Useful for tracking churn. |

Everything else about an operator — endpoints, verifier keys, supported features, contact email — lives in their well-known doc. This file deliberately does not duplicate that information.

---

## How to add yourself

1. Publish a valid `/.well-known/handshake-v0.2.json` on your domain. See the [schema](https://kitsuno.ai/handshake/v0.2/well-known.json).
2. Confirm it resolves over HTTPS, returns `application/json`, and validates against the schema.
3. Open a pull request adding a single entry to the `feeds` array in `feeds.json`. Keep the array sorted alphabetically by `operator_domain`.
4. Update `updated_at` to the current ISO datetime.

Example PR title: `add <operator-domain>`.

Example diff:

```diff
   "feeds": [
+    {
+      "operator_name": "Acme ATS",
+      "operator_domain": "acme.example.com",
+      "well_known_url": "https://acme.example.com/.well-known/handshake-v0.2.json",
+      "protocol_version": "v0.2",
+      "added_at": "2026-06-01"
+    },
     {
       "operator_name": "Kitsuno",
       ...
     }
   ]
```

### What a maintainer will check

- The `well_known_url` resolves over HTTPS and returns 2xx.
- The document validates against [`well-known.json`](https://kitsuno.ai/handshake/v0.2/well-known.json).
- The `operator_domain` in your PR matches the host serving the URL.
- The `protocol_version` matches what's declared in the well-known doc.

No editorial review of the operator itself. If your well-known doc validates and resolves, you're in.

### Removal

Two ways:
1. Open a PR removing your entry. Maintainer merges it.
2. Stop serving your `/.well-known/handshake-v0.2.json`. Once it fails to resolve for some grace period (currently 14 days), a maintainer removes the entry. Either route is fine.

---

## Forks are welcome

If you want a different curation policy — stricter verification, narrower scope, specific industries, your own region — fork this repository and run your own list. There is no protocol-level concept of "the official registry." Foreign agents may consume one aggregator, several, or none at all.

If you publish a fork or an alternative aggregator, you can self-declare in your operator well-known doc via the `aggregator_listings` field. That's purely informational; it doesn't grant any authority.

---

## License

Apache License 2.0. See [LICENSE](LICENSE).
