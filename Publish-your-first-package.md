# Publish your first HELLO OS package

**Can I install HELLO OS from GitHub Packages today?** Not yet. The package page is empty, and the repository currently has no workflow that publishes an image. The npm metadata is marked private, so HELLO OS is not configured for npm publishing. The project already has a Dockerfile with separate [0mweb and [0mmcp image targets, making GitHub Container Registry (GHCR) the suitable first package format.

> Publishing instructions only: no GHCR image was published as part of this documentation change. The upcoming GitHub Release provides source archives; it does not create a container image or native installer.

## Current package layout

The Dockerfile defines two Compose services: the Next.js web app and the MCP sidecar. For an image-based distribution, publish them as two GHCR packages so they can be updated and versioned together:

- [0mghcr.io/codesbyfebin/hello-os-web
- [0mghcr.io/codesbyfebin/hello-os-mcp

The root Compose configuration currently builds these images from source. It is not yet configured to pull published images from GHCR. Do not assume that publishing the images automatically changes the Compose deployment.

## Publish from a local checkout

Use a clean checkout of the exact release tag. Replace [0m0.2.1 below with the version you are publishing.

1. Create a GitHub personal access token with the [0mwrite:packages scope. Keep it private; do not paste it into this wiki, shell history, or a commit.
2. Authenticate to GHCR. Supply the token through a local environment variable:

   [0mbash
   export CR_PAT='YOUR_TOKEN'
   echo "$CR_PAT" | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
   unset CR_PAT
   [0m

3. Build the two image targets from the repository root:

   [0mbash
   docker build --target web -t ghcr.io/codesbyfebin/hello-os-web:0.2.1 .
   docker build --target mcp -t ghcr.io/codesbyfebin/hello-os-mcp:0.2.1 .
   [0m

4. Push the versioned images:

   [0mbash
   docker push ghcr.io/codesbyfebin/hello-os-web:0.2.1
   docker push ghcr.io/codesbyfebin/hello-os-mcp:0.2.1
   [0m

5. Open the [HELLO OS package page](https://github.com/CodesbyFebin/Hello-OS/packages), select each package, connect it to this repository, and choose package visibility deliberately. A public source repository does not make every package public automatically.

## Recommended automated publishing

The repository does not yet contain a GHCR publish workflow. Before enabling tag-triggered publishing, add a reviewed GitHub Actions workflow that:

- runs only after CI succeeds for the tagged commit;
- sets minimal permissions: [0mcontents: read and [0mpackages: write;
- builds both Dockerfile targets and pushes immutable version tags (and optionally a moving [0mlatest tag);
- labels each image with the source repository and release version;
- supports provenance or SBOM publication if the build setup is verified for it.

GitHub documents the workflow-based [package publishing flow](https://docs.github.com/en/packages/managing-github-packages-using-github-actions-workflows/publishing-and-installing-a-package-with-github-actions) and [container image publishing guide](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images). Those docs describe GitHub behavior; they do not mean this repository already has the workflow.

## Before announcing a package

- Confirm the tagged commit matches the intended release and CI passed.
- Verify each pushed image digest and test pulling the versioned tags on a clean host.
- Confirm the package is linked to this repository and has the intended visibility.
- Document required environment variables, persistent volumes, ports, and upgrade/backup steps.
- Do not describe the image as a supported production deployment until security and upgrade behavior are reviewed.

## Related HELLO OS pages

[Current implementation and audit](Current-Implementation-and-Audit) · [API and MCP operations](API-and-MCP-Operations) · [Roadmap and infrastructure limits](Roadmap-and-Infrastructure-Limits)