# 🖖 Starfleet GitOps

This repository holds the Kubernetes configuration used to deploy the [Star Trek Quiz](https://github.com/dsohar/star-trek-quiz) course project and Podinfo with Argo CD.

Jenkins builds and scans the application, renders its Helm chart, and pushes the resulting manifest here. Argo CD running on the AWS K3s cluster watches this repository and deploys the application. Jenkins can run separately from the target cluster.

## Repository structure

```text
GitOps/
├── configuration/
│   ├── cert-manager-applicationset.yaml
│   ├── letsencrypt-issuer.yaml
│   ├── monitoring-applicationset.yaml
│   ├── project.yaml
│   └── systems-applicationset.yaml
└── systems/
    └── engineering/
        └── dev/
            ├── podinfo.yaml
            └── star-trek-quiz.yaml
```

- `configuration/cert-manager-applicationset.yaml` defines the ApplicationSet that installs cert-manager.
- `configuration/letsencrypt-issuer.yaml` defines the certificate issuer used for Grafana HTTPS.
- `configuration/monitoring-applicationset.yaml` defines the ApplicationSet that installs Prometheus and Grafana from a Helm chart.
- `configuration/project.yaml` defines the Argo CD project and its permitted destinations.
- `configuration/systems-applicationset.yaml` defines the ApplicationSet that discovers dev manifests and generates Argo CD Applications.
- `systems/<department>/<environment>/<application>.yaml` contains a rendered Kubernetes manifest for an application.
- `systems/engineering/dev/podinfo.yaml` contains the Podinfo manifest, discovered by the same ApplicationSet as the quiz.

## Deployment workflow

1. Jenkins builds and scans the application image, then pushes it to Docker Hub with a build-numbered tag.
2. Jenkins renders the application's Helm chart using that image tag.
3. Jenkins commits the rendered manifest to `systems/<department>/<environment>/star-trek-quiz.yaml`.
4. The Argo CD ApplicationSet discovers manifests under `systems/*/dev/*.yaml` and creates an Application for each file.
5. Argo CD automatically syncs the manifest to the AWS K3s cluster. The department name determines the destination namespace; for example, `engineering/dev` deploys to the `engineering` namespace.

The Jenkins job offers department and environment parameters, defaulting to `engineering` and `dev`. Its environment choices are `dev`, `qa`, and `prd`.

## Environments

Only **dev** is currently configured for discovery and deployment. The folder structure allows `qa` and `prd` to be added later, but their clusters and Argo CD destination mappings have not been configured.

Running Jenkins with a different environment selection builds a new image and writes a manifest to that environment's folder. A manual promotion of an already-tested image would instead involve copying and committing the chosen manifest - that promotion workflow has not been configured or tested.

## Argo CD behavior

Generated Applications use:

- **Automatic sync** to apply changes committed to Git.
- **Self-healing** to restore managed resources if they drift from the desired state.
- **Pruning** to delete managed resources removed from their desired manifest.
- **Namespace creation** when the department namespace does not already exist.

The ApplicationSet uses `preserveResourcesOnDeletion: true` to preserve child resources when a generated Application is deleted. This setting does not disable pruning during normal synchronization.

## Applying Argo CD configuration

The project and ApplicationSet can be applied to a cluster where Argo CD is already installed:

```bash
kubectl apply -f configuration/project.yaml
kubectl apply -f configuration/systems-applicationset.yaml
```

On AWS, the Terraform bootstrap script applies the Argo CD project, ApplicationSets and certificate issuer during instance startup. Changes to those configuration files in Git are not automatically reapplied to an already-running cluster; they take effect on a fresh bootstrap or when applied separately. The Applications created by the ApplicationSets continue to sync their configured sources automatically.

The project permits the department namespaces listed in `project.yaml`. Add a destination there before expecting an Application to deploy to a new namespace.

## Rollback

To roll back a deployment, restore the desired version of the application's manifest in Git and commit the change. Argo CD will then synchronize the restored manifest. Check the Application in Argo CD to confirm it is **Synced** and **Healthy**.
