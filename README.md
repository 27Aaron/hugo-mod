## Usage

Edit `config/_default/module.toml`:

```toml
[[imports]]
disable = false
path = "github.com/27Aaron/hugo-mod"
```

Then run `hugo server` to download automatically.

## Update

```bash
hugo mod get -u
```
