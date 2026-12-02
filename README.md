# 🖖 Starfleet GitOps

This repository holds the Kubernetes manifests used to deploy the [Star Trek Quiz](https://github.com/dsohar/star-trek-quiz) course project with Argo CD.

Jenkins builds and scans the application, renders its Helm chart, and pushes the resulting manifest here. Argo CD watches the repository and deploys changes to the local Kubernetes cluster.

## Repository structure

```text
GitOps/
├── configuration/
│   ├── project.yaml
│   └── systems-applicationset.yaml
└── systems/
    └── engineering/
        └── dev/
            └── star-trek-quiz.yaml
```

- `configuration/project.yaml` defines the Argo CD project and its permitted destinations.
- `configuration/systems-applicationset.yaml` defines the ApplicationSet that discovers dev manifests and generates Argo CD Applications.
- `systems/<department>/<environment>/<application>.yaml` contains a rendered Kubernetes manifest for an application.

## Deployment workflow

1. Jenkins builds and scans the application image, then pushes it to Docker Hub with a build-numbered tag.
2. Jenkins renders the application's Helm chart using that image tag.
3. Jenkins commits the rendered manifest to `systems/<department>/<environment>/star-trek-quiz.yaml`.
4. The Argo CD ApplicationSet discovers manifests under `systems/*/dev/*.yaml` and creates an Application for each file.
5. Argo CD automatically syncs the manifest to the local cluster. The department name determines the destination namespace; for example, `engineering/dev` deploys to the `engineering` namespace.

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

The project permits the department namespaces listed in `project.yaml`. Add a destination there before expecting an Application to deploy to a new namespace.

## Rollback

To roll back a deployment, restore the desired version of the application's manifest in Git and commit the change. Argo CD will then synchronize the restored manifest. Check the Application in Argo CD to confirm it is **Synced** and **Healthy**.