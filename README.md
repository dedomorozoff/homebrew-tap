# Homebrew tap

This directory is the content of the `dedomorozoff/homebrew-tap` repository:
`Formula/dmed.rb` installs the prebuilt GitHub Release binary for macOS and
Linux (amd64/arm64).

Users install with:

```sh
brew tap dedomorozoff/tap
brew install dmed
# or in one line:
brew install dedomorozoff/tap/dmed
```

`brew tap dedomorozoff/tap` maps to the GitHub repository
`dedomorozoff/homebrew-tap` (Homebrew strips the `homebrew-` prefix).

## Publishing the tap (maintainer)

Create the repository `dedomorozoff/homebrew-tap` once on GitHub and copy
`Formula/dmed.rb` into it (the tap repository needs no other files). Then:

```sh
brew tap dedomorozoff/tap
brew install dmed
brew test dmed
brew audit --strict --online dedomorozoff/tap/dmed
```

## Release checklist

For every new release:

1. Update the four `url` tags and `sha256` values in `Formula/dmed.rb`. The
   checksums are the release assets `dmed-darwin-{amd64,arm64}` and
   `dmed-linux-{amd64,arm64}` (GitHub's release API reports each asset's
   `digest` as `sha256:…`).
2. Copy the updated formula to `dedomorozoff/homebrew-tap`.
3. Run `brew audit --strict --online dedomorozoff/tap/dmed` and
   `brew test dedomorozoff/tap/dmed`.

The formula has no build dependency on Go: it packages the standalone binary
directly, so a release does not wait on a tap CI rebuild.
