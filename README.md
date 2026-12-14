# AutoByteus applications

The signed list of applications that AutoByteus offers on its **Applications** page and that
[autobyteus.com/apps](https://autobyteus.com/apps/) shows, and the checks that stand between a pull request and that
list. This repository holds no application code: each application is released from its publisher's own repository,
and this list points to the released file.

## How an application gets into the list

Anyone can propose an application by pull request. You do not need to ask first.

1. **Release the package file.** In your application project run `autobyteus-app release` (the devkit). It
   type-checks, packs and writes `dist/<application-id>-<version>.tar.gz`, and prints the file's `sha256` and a
   listing entry to fill in (`publisher`, `packageUrl`). Publish the `.tar.gz` where AutoByteus can download it
   without signing in, for example as a release asset of your own repository.
2. **Open a pull request** that adds your entry to `applications-listing.json` (the entry is described below). In the
   description, say what the application does, which outside services its backend calls, and where its source is.
3. **The checks run on the pull request.** `scripts/check-listing.mjs` reads every entry the way AutoByteus does,
   downloads each package, and proves that its SHA-256 is the entry's, that it holds exactly one application folder
   named like the application part of the entry's `id`, that it holds only files and folders, and that the versions
   the entry `requires` are the ones its manifest and backend bundle declare.
4. **We review its security** (see "What we check before signing"). We may ask questions in the pull request.
5. **A maintainer merges and runs "Release the listing"** (Actions). It runs the checks again, signs the listing and
   replaces the two assets of the release `listing`: `applications-listing.json` and `applications-listing.json.sig`.
   Nothing is released by a merge alone. AutoByteus and autobyteus.com/apps show the new list within minutes.

An update is the same steps with a new version: a new package file and a pull request that changes your entry.

### What we check before signing

An application's backend runs on the user's computer with the user's rights, so we read it before we sign.

- **Publisher:** who publishes it, and that the `id`'s publisher part is theirs.
- **Package contents:** only the application; no hidden or unused executables, no minified code we cannot match
  to its source.
- **What the backend does:** files it reads or writes, programs it starts, nothing outside what the application
  needs.
- **Agents and tools:** what its agents may do, and that it asks the user before acting outside the application.
- **Network calls:** which services it contacts and what it sends; nothing sent without the user knowing.
- **Secrets:** no keys or passwords in the package; it never collects, stores or passes on the user's logins.
- **Updates:** each new version gets the same review.

We may decline an application or remove it from the list later.

## The listing file (frozen across AutoByteus versions)

```json
{
  "applications": [
    {
      "id": "acme/todo",
      "name": "Todo",
      "description": "A todo list for your agents.",
      "publisher": "Acme",
      "version": "1.0.0",
      "icon": "data:image/png;base64,iVBORw0KGgo…",
      "translations": { "zh-CN": { "name": "待办", "description": "…" } },
      "requires": { "manifestVersion": "5", "frontendSdkContractVersion": "6", "backendDefinitionContractVersion": "7" },
      "packageUrl": "https://github.com/acme/todo/releases/download/v1.0.0/todo-1.0.0.tar.gz",
      "sha256": "<64 lowercase hex characters>"
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `id` | `<publisher>/<application>`, each part lowercase letters, digits and dashes. The application part is the folder name `applications/<id>/` in the package. |
| `name`, `description`, `publisher` | What the card shows. |
| `version` | `x.y.z`, the released package. A higher version is offered as an update. |
| `icon` | `data:image/png`, `svg+xml`, `webp` or `jpeg;base64,…`, at most 65 536 characters. |
| `translations` | Optional; per language `{ name?, description? }`. |
| `minimumAutoByteus` | Optional version label, such as `1.5.16-beta.9`: the oldest AutoByteus that runs this version. It is usually the minimum in the SDK compatibility table for the SDK the application was built with, and stays lower when a newer SDK changes only code bundled into the application and the contracts stay the same. It tells users which AutoByteus release to get. It does not replace the contract check. |
| `requires` | What the application needs from AutoByteus: today `manifestVersion`, `frontendSdkContractVersion` and `backendDefinitionContractVersion`, each equal to what the package declares. An AutoByteus that does not know a key, or the value, shows the entry as "Needs a newer AutoByteus" and offers no Install. |
| `packageUrl` | An `https:` URL of the package file, at most 100 MiB. |
| `sha256` | The package file's SHA-256, lowercase hex. AutoByteus refuses a download that does not match. |

The contract only grows by optional fields. A field AutoByteus does not know is ignored; an entry that fails the rules
above is skipped by the AutoByteus that reads it, and a list that fails its signature is not used at all.

## The signature

`applications-listing.json.sig` is the base64 Ed25519 signature over the exact bytes of `applications-listing.json`.
`listing-public-key.pem` is the public key that every released AutoByteus carries; the private key is the repository
secret `APPLICATIONS_LISTING_SIGNING_KEY` and one backup held by the founder. **Never change the public key by itself:**
every installed AutoByteus refuses a list signed with another key, so a new key is a coordinated release of
AutoByteus. The workflow "Check the signing key" proves, without publishing anything, that the secret matches the public key.

## Try an entry before it is released

Sign a copy of the listing with a key of your own (`scripts/sign-listing.mjs` with your own key pair and `--public-key`), host the two files, and start a development node with these two environment variables (read once, at start):

```bash
AUTOBYTEUS_APPLICATIONS_LISTING_URL=https://example.test/applications-listing.json   # the .sig is the same URL plus ".sig"
AUTOBYTEUS_APPLICATIONS_LISTING_PUBLIC_KEY="$(cat my-public-key.pem)"
```

This is no way around "only what AutoByteus signed": whoever sets a node's environment already controls that computer.

## This repository

| Path | What |
| --- | --- |
| `applications-listing.json` | The list. Starts empty. |
| `listing-public-key.pem` | The public key (written once by the founder's setup). |
| `scripts/check-listing.mjs` | The entry and package checks. Node 22 and `tar`; no dependency. |
| `scripts/sign-listing.mjs` | Signs the list and proves the signature with the public key. |
| `tests/` | `node --test "tests/*.test.mjs"` |
| `.github/workflows/release-listing.yml` | The check on every pull request; the release when a maintainer starts it. |
| `.github/workflows/check-signing-key.yml` | The secret matches the public key; publishes nothing. |
