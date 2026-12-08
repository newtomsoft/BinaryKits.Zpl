# BinaryKits.Zpl

**Community-maintained continuation of [BinaryKits/BinaryKits.Zpl](https://github.com/BinaryKits/BinaryKits.Zpl).**

This repository continues development from the original project and is maintained independently by the community. It is not an official or authorized successor, and is not affiliated with or endorsed by Binary Kits Pte. Ltd.

The original project and its history are available at [BinaryKits/BinaryKits.Zpl](https://github.com/BinaryKits/BinaryKits.Zpl). Please use this repository's issue tracker and pull requests for support and contributions to this continuation.

Because NuGet ownership of the original package IDs has not transferred, this continuation uses new IDs prefixed with `NewTomSoft.BinaryKits.Zpl.*`. These are separate packages; consumers must update their package references from `BinaryKits.Zpl.*` to the corresponding `NewTomSoft.BinaryKits.Zpl.*` IDs.

## Publishing packages

Publishing runs when a GitHub Release is published. The workflow tests and packs all four packages, then uses GitHub OIDC Trusted Publishing to obtain a short-lived NuGet credential; no long-lived NuGet API key is stored in GitHub.

Before publishing:

1. On NuGet.org, create a Trusted Publishing policy for the NuGet account that will own these packages. Set the GitHub repository owner to `newtomsoft`, repository to `BinaryKits.Zpl`, and workflow file to `publish.yml`; leave the environment empty.
2. Allow publishing new packages and new versions for `NewTomSoft.BinaryKits.Zpl.*` in the policy.
3. Add a repository Actions variable named `NUGET_USER` with the NuGet profile username (not the email address).
4. Update package versions in the project files, then publish a GitHub Release to start the workflow.