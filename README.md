# Macos27

Linux Cloud Agent environment with nested virtualization (`/dev/kvm`).

## macOS 27 on GitHub Actions

`.github/workflows/macos27.yml` runs on GitHub's free `xcode-27` runner (macOS 27 Golden Gate, Apple silicon) and prints the macOS version, hardware and installed Xcodes. It runs on every push to `main`, on pull requests, and on demand from the Actions tab ("Run workflow"). Add your own build or test steps to it.
