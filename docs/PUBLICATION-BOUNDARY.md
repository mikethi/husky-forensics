# Publication Boundary

This repository is public. Git history is durable and may be copied or
indexed. Treat every committed value as permanently disclosed.

## Excluded

Do not publish:

- Raw key material or derived secrets.
- `key.txt`, `keys66666666.txt`, or related secret-bearing database dumps.
- SIM PINs, passwords, access tokens, cookies, or authentication material.
- Private signing keys or device-unique credentials.
- Raw mailbox payloads that may contain secret material.
- Unreviewed device dumps, binary firmware, or complete filesystem images.
- `.git`, `.repo`, caches, build outputs, or unrelated personal files.

## Included by this initial publication script

This script creates curated Markdown summaries and a metadata-only local
evidence inventory. The inventory records file paths relative to selected
local report roots, file sizes, and SHA256 hashes. It does not copy the
underlying local report files.

## Limitations

The secret-pattern scan in the publication script is a basic precaution,
not a comprehensive secret audit. Review every generated file and every
commit before pushing. Do not rely on a grep scan as proof that a file is
safe to publish.
