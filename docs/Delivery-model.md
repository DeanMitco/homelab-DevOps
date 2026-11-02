## Delivery model

1. An app repo contains source, tests, Dockerfile, and a versioned deployment base.
2. Continous Integration tests the backend or my web app, builds its image then scans it, and publishes the accepted artifact at last.
3. A reviewed change in this repo selects that image digest and the corresponding deployment-base revision for the homelab.
4. Argo Continous Deployment applies the desired state to the K3s. Azure environment selects the same application artifact in its own deployment config.