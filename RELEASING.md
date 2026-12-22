# Releasing a build

Every release carries two copies of the installer:

1. `PRODUCT-VERSION-Setup.exe` — the versioned file, kept forever.
2. `PRODUCT-Setup.exe` — the same bytes with no version in the name.

The second one is what the website and every customer message link to, through the
stable GitHub URL:

    https://github.com/blalramdane/<repo>/releases/latest/download/PRODUCT-Setup.exe

`latest` always resolves to the newest published, non-draft, non-prerelease release,
so that URL never changes. If a release ships without the version-free asset, the
stable URL returns 404 on the day it becomes latest — attach both names every time.

Do not delete an older release while it is still one of the last three versions of
that product, and never attach a build that carries real customer data, real catalog
prices, license keys, or the license generator.
