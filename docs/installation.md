# Installation

## Download a pre-built binary (recommended)

Go to the [GitHub Releases](https://github.com/redhat-best-practices-for-k8s/kpi-collection-tool/releases) page and download a pre-built archive. Current release assets are **Linux amd64** (`*-x86_64.tar.gz`) and **macOS Apple Silicon** (`*-arm64.tar.gz`). Archive names do not encode the OS — pick the asset that matches your machine. Extract it.

You can run the binary directly from the extracted directory:

```bash
./kpi-collector --help
```

Or move it to a directory on your PATH so it's available everywhere:

```bash
sudo mv kpi-collector /usr/local/bin/
kpi-collector --help
```

No Go toolchain or build dependencies required.

> [!NOTE]
> All examples in this documentation assume `kpi-collector` is on your
> PATH. If you prefer not to move it, replace `kpi-collector` with the
> full path to the binary wherever it appears.

## Using `go install`

If you have Go 1.27+ installed (see `go.mod`):

```bash
go install github.com/redhat-best-practices-for-k8s/kpi-collection-tool/cmd/kpi-collector@latest
```

Verify:

```bash
kpi-collector --help
```

If the command is not found, add `~/go/bin` to your PATH:

```bash
export PATH="$HOME/go/bin:$PATH"
```

## From Source

Clone the repo and build locally:

```bash
git clone https://github.com/redhat-best-practices-for-k8s/kpi-collection-tool.git
cd kpi-collection-tool
make build
```

This produces a statically linked `kpi-collector` binary in the project root
(`CGO_ENABLED=0`, with version ldflags).

To install into `~/go/bin` via `go install` (rebuilds the package; does **not**
reuse the static `make build` artifact or its ldflags):

```bash
make install
```

To install the latest published module without cloning this repo:

```bash
make install-kpi-collector
```

Other useful targets: `make build-darwin-arm64`, `make build-debug`,
`make build-dynamic-linking`.

## Uninstall

```bash
# If installed via make install
make uninstall

# If installed via go install
rm ~/go/bin/kpi-collector

# If installed manually
rm /usr/local/bin/kpi-collector
```
