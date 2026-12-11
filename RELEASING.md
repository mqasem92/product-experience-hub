# Publishing standards

For maintainers. You normally say "Publish … on the Hub" in the Product Experience Builder, which follows this page and shows you the result before anything is published.

## Rules

- **One release per package version.** A published file, version or tag never changes; a correction is the next version. Titles, descriptions and pages may be improved at any time, with approval.
- **Only reviewed content.** A bundle: every page looked at, no real people, no customer data. A Knowledge Base: only documentation that everybody invited here may have.
- **Only facts from the package.** Counts, coverage, editions, sizes and checksums come from the package itself. Say what is missing, if somebody would expect it. No marketing language, no plans for the future.
- **Only what exists.** No empty sections and no "coming soon".

## Names

| | Release title | Tag | File |
|---|---|---|---|
| **Knowledge Base** | `Informatica — Knowledge Base — v3` | `informatica-kb-v3` | `informatica-v3.kb.zip` |
| **Reference Bundle** | `Informatica — Reference Bundle — Business Glossary Essentials — v1` | `<bundle id>-v1` | `<bundle id>-v1.pxbundle` |

Product first, then type, then the bundle's name, then the version. A bundle of several products starts with `Cross-Product`.

## Organization

- **`README.md`**, the homepage: purpose, products, types of content. Changes only for a new product (a logo card) or a new type of content.
- **`products/<product>.md`**, the catalog: one page per product, plus `cross-product.md` when there is such a bundle. It lists the **latest approved version** of each package; older versions stay under Releases.
- **`assets/<product>.png`**: the official logo, unchanged, on a white 720 × 260 card, readable in light and dark mode.

**A product page** has, in this order: path, logo, title, one sentence; `## Knowledge Bases`; `## Reference Bundles`. Leave out a section with nothing in it. From four bundles, group them under `###` headings by service or capability, and make each bundle a `####` heading.

**Every package entry** has: title, one or two sentences on its value, coverage, a line `**Version N** · count · size · [Full details](release)`, the download link, and the installation line.

    **[⬇ Download <title> v<N>](https://github.com/mqasem92/product-experience-hub/releases/download/<tag>/<file>)**

    Move the file, without unzipping it, to `workspace/inbox/knowledge/` and say "Sync my inbox" in Claude Code.

For a Reference Bundle the folder is `workspace/inbox/bundles/`, and the coverage is the list of its demos and guides.

## Release descriptions

They must let somebody decide before downloading. Start with the download line, then the parts in this order. Leave out a part that does not apply.

**Knowledge Base** (example: the [Informatica release](https://github.com/mqasem92/product-experience-hub/releases/tag/informatica-kb-v3))

    **[⬇ Download <file>](<download link>)** · Version <N> · <size> · [All <product> content](<product page>)

    <What it is and who should install it.>

    ## What it covers
    <Table: area, number of documents when known, what it includes.>
    **How current it is:** <editions or date collected>
    **Not included:** <what somebody would expect and not find>

    ## How it improves your demos and guides
    <Same text in every Knowledge Base release.>

    ## Install
    <Requirements; download, do not unzip, workspace/inbox/knowledge/, "Sync my inbox"; ignore "Source code".>

    <Use restriction, SHA-256>

**Reference Bundle**

    **[⬇ Download <file>](<download link>)** · Version <N> · <size> · [All <product> content](<product page>)

    <What it contains and its business or learning value.>

    ## Who it is for
    <Intended users, supported use cases and the capabilities shown.>

    ## What is inside
    <Table: each Reference Demo and Guide Reference, its type, and one sentence on what it shows or teaches.>

    ## What you can create with it
    <Two to four example requests in the user's words, each possible with exactly these references.>

    ## Install
    <Requirements; recommended Knowledge Bases, linked; download, do not unzip, workspace/inbox/bundles/, "Sync my inbox"; ignore "Source code".>

    <From version 2: what changed.>
    <SHA-256>

## Publish

1. Write the release description and the catalog change; show both, with file, size and SHA-256. **Wait for approval.**
2. Create a **draft** release (without the "Latest" label, which makes no sense across products), upload the file, download it again and compare the SHA-256.
3. Publish the release, then update the product page in one commit.
4. Check: the title and tag follow the names above, every link works, and the repository is still private.

**Retire:** remove the entry from the product page and add ` (retired)` to the release title. **Delete:** remove the entry, the release and its tag.
