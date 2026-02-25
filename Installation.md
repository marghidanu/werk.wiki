## macOS

Werk is available for macOS via Homebrew:

```
brew tap marghidanu/werk
brew install werk
```

## Get the binaries

Pre-built binaries for Linux and macOS are available on the [releases](https://github.com/marghidanu/werk/releases) page. The Linux binary is statically linked; the macOS binary requires the system-provided libraries.

## Docker

Pull the image from GitHub Container Registry:

```
docker pull ghcr.io/marghidanu/werk
```

Run it directly:

```
docker run --rm -v $(pwd):/opt/workspace ghcr.io/marghidanu/werk run
```

The Docker image includes [gitleaks](https://github.com/gitleaks/gitleaks) for automatic secret redaction.

## Building from source

Ensure you have [Crystal](https://crystal-lang.org/install/) installed (>= 1.19.0). Clone the repository and build:

```
git clone https://github.com/marghidanu/werk.git
cd werk
shards install
shards build --release --no-debug
```

The binary will be available under `bin/`. Copy it somewhere in your `PATH`:

```
sudo cp bin/werk /usr/local/bin
```

### Dependencies

Werk has two optional runtime dependencies:

- **Docker** - Required for jobs using the `docker` executor.
- **gitleaks** - Required for automatic secret redaction in job output. Install via `brew install gitleaks` (macOS) or download from the [releases page](https://github.com/gitleaks/gitleaks/releases).
