# RuboCop Ruby style prayers

Community Ruby Style Guide packaged as an agent-facing pray fragment and skill. The human guide remains upstream.

Unofficial GitHub fork of [rubocop/ruby-style-guide](https://github.com/rubocop/ruby-style-guide), converted into [pray](https://github.com/kiskolabs/pray) packages. This repository is not affiliated with or endorsed by the upstream authors.

Upstream text is CC BY 3.0. Attribute the Ruby Style Guide contributors when redistributing. Packaging files are MIT.

Standing rules render into `AGENTS.md`. Situational procedures render as skills under `.agents/skills/`.

## Install pray

```sh
cargo install pray-cli --locked
```

Use pray 1.33.0 or newer.

## Use from a git source

```prayfile
prayfile "1"

source "rubocop", git: "https://github.com/Prayfile/rubocop-style-prayers.git", path: "prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "prayfile/getting-started", "~> 0.1", export: "guidance"
  pray "prayfile/overview", "~> 0.1", export: "guidance"
  pray "prayfile/ruby-style", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "prayfile/ruby-style", "~> 0.1", export: "skill"
end
```

## Use from a path checkout

```prayfile
prayfile "1"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "prayfile/getting-started", path: "../rubocop-style-prayers/prayers/getting-started", export: "guidance"
  pray "prayfile/overview", path: "../rubocop-style-prayers/prayers/overview", export: "guidance"
  pray "prayfile/ruby-style", path: "../rubocop-style-prayers/prayers/ruby-style", export: "guidance"
end

tree ".agents/skills" do
  pray "prayfile/ruby-style", path: "../rubocop-style-prayers/prayers/ruby-style", export: "skill"
end
```

Then:

```sh
pray install
pray verify
```

## Package catalog

- `prayfile/ruby-style` - Community Ruby Style Guide as pray fragment and skill

## Develop this repository

```sh
pray install
pray verify
pray package
```

Source prayers live under `prayers/<name>/`. Git install reads that path source. This repository does not publish a `prayers/v1/` catalog yet.
