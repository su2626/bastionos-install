# BastionOS installer

The public bootstrap script of [BastionOS](https://bastion-os.com). It holds
no secret and no BastionOS code: it fetches the deployment bundle of the
version you ask for (Compose files, OpenBao configuration, operating
scripts and the `bastionos` command) from its public image on ghcr.io,
then asks its questions and starts the stack.

```sh
curl -fsSL https://bastion-os.com/install.sh | sudo bash
```

With no version it installs the latest release (`BASTION_LATEST` at the top
of `install.sh`); name one to pin it (`… | sudo bash -s 1.5.3`). If you
would rather read the script before running it:

```sh
curl -fsSLO https://bastion-os.com/install.sh
less install.sh
sudo bash install.sh
```

- Requires Docker with Compose 2.24 or later, and openssl.
- The Community images (`ghcr.io/su2626/bastionos/*`) are public: no account
  or token is needed. Enterprise images are delivered to customers with
  their license; for a private registry or mirror, set
  `BASTION_REGISTRY_USER` and `BASTION_REGISTRY_TOKEN`.
- Installs in `/var/dck/bastionos` (`--dir` to change). Run again on an
  installed host to upgrade.
- Before running anything it checks the cosign signature of the installer
  image (signed by BastionOS's CI without a key, through GitHub Actions
  OIDC, and logged in the public Sigstore logs) and runs it by digest. It
  needs `tuf-repo-cdn.sigstore.dev` and `rekor.sigstore.dev`.
  Every version is checked.
- Without Internet access: `bash install.sh --bundle bastionos-airgap-<version>-linux-amd64.tar --pubkey release.pub`.

`https://bastion-os.com/install.sh` serves this very file from the `main`
branch; `https://raw.githubusercontent.com/su2626/bastionos-install/main/install.sh`
still works.

Afterwards: `bastionos status`, `bastionos backup`, `bastionos upgrade <version>`.

`install.sh` is a copy of `deploy/install/install.sh` in the BastionOS
repository (ADR-0095); change it there first.
