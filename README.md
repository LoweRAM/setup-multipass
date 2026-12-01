# Setup Multipass

A GitHub Action to install and configure [Canonical Multipass](https://multipass.run/) on GitHub-hosted and self-hosted runners.

## Supported Platforms

* **Linux** (`snap install multipass`)
* **macOS** (`brew install --cask multipass`)
* **Windows** (`multipass.msi`)

## Usage

```yaml
steps:
  - uses: lengau/setup-multipass@main
    with:
      wait: true
  - run: multipass version
```

## Inputs

| Name | Description | Default |
| --- | --- | --- |
| `wait` | Wait for Multipass to complete install, startup, and remote image index update | `true` |

## Runner Caveats

* Launching Multipass VMs in CI requires hardware/nested virtualization support on the runner (for example, KVM on Linux or Virtualization.framework on macOS).
* On macOS, the action configures `multipass` to run via `sudo` as a workaround for [canonical/multipass#4588](https://github.com/canonical/multipass/issues/4588).

## License

See [LICENSE](LICENSE).
