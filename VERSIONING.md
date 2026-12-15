# PM Job Getaway — Versioning Rule

Every version of the platform is stored segment-wise in GitHub so the old
version is always preserved and every update gets its own named entry.

## Naming convention

| Change type | Version bump | Example |
|---|---|---|
| New feature, big change, improvement, upgrade | Next major | `v2.0-box-design`, `v3.0-<name>` |
| Small fix / minor correction | Minor | `v2.1-<name>` |
| Routine 12h job sweep / data refresh | No version | Data update only |

## Going-forward rule

1. Any new feature, big change, improvement or upgrade = new major version
   entry (`versions/v<major>.0-<name>/` in the private code repo +
   changelog entry in [VERSIONS.md](VERSIONS.md)).
2. Small fixes = minor version entry the same way.
3. Old version entries are never edited or deleted.
4. Each entry records segment-wise changes: Design / Features / Data / SEO.
