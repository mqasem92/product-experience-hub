# For maintainers

You normally say "Publish the glossary bundle on the Hub" in the Product Experience Builder. This is what happens, and the rules.

- One release per file and version. Tag: the bundle's name and version (`cdgc-glossary-v1`); for a Knowledge Package `<id>-kb-v<N>` (`informatica-kb-v3`). A published version never changes: a correction
  is the next version.
- Only bundles that were reviewed and approved. Look at every page first: no real people, no customer data.
- Only documentation that everybody invited to this Hub may have.

Steps: create a **draft** release with the file → download it again and compare its sha256 → publish the release → update the product page (and the catalog above, for a new product) in one commit.

Release text:

    <One sentence: what is inside.>

    Contents: <references>
    Needs Product Experience Builder <version> or newer.
    Install: put the file into workspace/inbox/bundles/ and say "Sync my inbox."
    sha256: <hash>

Retire: remove the line from the product page and add "(retired)" to the release title. Delete: remove the line, the release and its tag.
