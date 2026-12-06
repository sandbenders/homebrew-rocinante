# homebrew-rocinante

The [Homebrew](https://brew.sh) tap for [rocinante](https://github.com/sandbenders/rocinante), a powerful and easy to learn language for pictures, animation, sound and interaction.

```
brew tap sandbenders/rocinante
brew install rocinante-lang
```

If Homebrew refuses to load the formula because the tap is not trusted, run `brew trust sandbenders/rocinante` and install again.

Then `roci examples` copies the examples to `~/rocinante/examples`, and `roci run` runs a sketch.

This works on Apple silicon Macs only. Other systems have their own downloads: see the
[releases page](https://github.com/sandbenders/rocinante/releases).

The formula in `Formula/rocinante-lang.rb` is generated for each release by `tools/release/manifests.sh` in the main repository, so changes
to it belong there.

Licence: 0BSD.
