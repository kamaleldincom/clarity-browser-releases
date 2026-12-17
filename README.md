# Clarity Browser releases

Built macOS releases of [Clarity Browser](https://clarityax.com/products/clarity-browser),
a private browser for Mac where you and your AI agent work side by side. This
repository holds only release files and notes; it contains no source code.

**Website:** [clarityax.com/products/clarity-browser](https://clarityax.com/products/clarity-browser) ·
**Docs:** [clarityax.com/docs/browser](https://clarityax.com/docs/browser/) ·
**Made by** [Clarity](https://clarityax.com), an AI & agentic product studio.

**Install:** download the `.dmg` from the [latest release](../../releases/latest),
drag Clarity to Applications, then open it. Because Clarity is not notarized by
Apple, macOS blocks the first launch: open System Settings → Privacy & Security
and click **Open Anyway**. You only need to do this once; Clarity keeps itself
up to date after that.

**Updates are signed.** Every release includes `latest-mac.json`, signed with a
key only the Clarity developer holds. Clarity checks that signature, and the
sha256 of the download, before installing anything.
