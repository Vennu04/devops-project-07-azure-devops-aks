# Practice Module — DevOps-Journey-Using-Azure-DevOps

A hands-on lab that walks the real Terraform modules and Azure Pipelines YAML already committed in `labs/1` through `labs/7`: provision AKS/ACR/Key Vault/App Insights with Terraform via Azure Pipelines, deploy the ASP.NET Core sample app with Helm, wire up CI/CD, verify the infrastructure with InSpec, and check monitoring.

## Prerequisites

- An Azure subscription and the Azure CLI (`az login`)
- An Azure DevOps organization + project
- Terraform CLI (or let the pipeline install it — `terraform_version: 1.2.6` is what the shipped pipelines pin)
- `kubectl`, `helm`, Docker
- Chef InSpec with the `inspec-azure` profile dependency (for lab 6)

## Part A — Initial setup (`labs/1-Initial-Setup`)

1. Create the Azure DevOps project and a service connection (Service Principal) named to match `backendServiceArm: 'azure-devops-journey-service-connection'`, or edit that variable in every `pipelines/*.yaml` to your own connection name.
2. Run `labs/1-Initial-Setup/scripts/create-terraform-storage.sh` to create the resource group + storage account + blob container that `providers.tf`'s `azurerm` backend expects (`devops-journey-rg` / `devopsjourneyazuredevops` / `tfstate`) — or point the backend config at your own names.
3. Run `labs/1-Initial-Setup/scripts/create-azure-ad-group.sh` to create the Azure AD group that will become the AKS admin group referenced by `role_based_access_control.azure_active_directory.admin_group_object_ids` in `aks.tf`.

**Checkpoint:** `az storage account show --name <your-account>` succeeds, and `az ad group show --group <your-group>` returns the new AKS-admins group's object ID.

## Part B — Provision infrastructure with Terraform via Azure Pipelines (`labs/2`)

1. Import `labs/2-AzureDevOps-Terraform-Pipeline/pipelines/lab2pipeline.yaml` as a new Azure Pipeline.
2. Edit `labs/2-AzureDevOps-Terraform-Pipeline/vars/production.tfvars` with your subscription-specific values (region, AKS admin group object ID from Part A, etc).
3. Run the pipeline manually and watch it go through its 3 stages: `validate` → `plan` → `apply`, each of which reinstalls Terraform 1.2.6 fresh via `TerraformInstaller@0` before running.
4. Confirm the `vnet`, `aks`, `acr`, and `log-analytics` modules under `terraform/modules/` all apply cleanly.

**Checkpoint:** `az aks list -o table` shows your new cluster, and `az acr list -o table` shows the ACR instance the modules created.

## Part C — Build and push the sample app to ACR (`labs/3`)

1. `cd labs/3-Deploy-App-to-ACR/aspnet-core-dotnet-core`
2. Build locally first: `docker build -t sampleapp:local .` then `docker run -p 8080:80 sampleapp:local` and confirm the Razor Pages site loads at `http://localhost:8080`.
3. Import `labs/3-Deploy-App-to-ACR/pipelines/lab3pipeline.yaml`, updating `containerRegistry` to your own ACR login server.
4. Run the pipeline's `Build` stage (the `Docker@2` task with `command: buildAndPush`) and confirm the image lands in ACR tagged with the pipeline's `$(Build.BuildId)`.

**Checkpoint:** `az acr repository show-tags --name <your-acr> --repository devopsjourney` lists your pushed build ID tag.

## Part D — Deploy to AKS (`labs/4`)

1. Read `labs/4-Deploy-App-AKS/1-Add-AKS-ACR-Role-Assignment.md` and confirm the Terraform in `terraform/modules/aks/aks.tf` grants the AKS kubelet identity `Virtual Machine Contributor` on the node resource group — this is what lets AKS actually pull from ACR without a separate imagePullSecret in many setups; the `values.yaml`'s `imagePullSecrets: []` default assumes this role assignment exists.
2. Apply the lab 4 Terraform (adds Key Vault + Application Insights modules on top of lab 2/3's infra) via `labs/4-Deploy-App-AKS/pipelines/lab4pipeline.yaml`.
3. Deploy with Helm: `helm upgrade --install sampleapp ./charts/sampleapp --set image.repository=<your-acr>.azurecr.io/devopsjourney --set image.tag=<build-id> --set applicationInsights.InstrumentationKey=<key-from-lab4>`
4. Or use the pipeline's raw-manifest path: `kubectl apply -f pipelines/scripts/aspnet.yaml` after creating the `aikey` secret as shown in the pipeline's `aks_deploy` stage.

**Checkpoint:** `kubectl get pods` shows 2 replicas Running (per `values.yaml`'s `replicaCount: 2`), and the Service's external IP/ingress serves the app.

## Part E — CI/CD (`labs/5`)

1. Add a CI trigger (e.g. `trigger: - main`) to your copy of the lab 4 pipeline, replacing the shipped `trigger: none`.
2. Make a trivial change to `Pages/Index.cshtml`, commit, and push.
3. Watch the pipeline auto-trigger through build → push → AKS deploy without manual intervention.

**Checkpoint:** the new build ID tag appears in ACR and the AKS Deployment's pods roll to the new image automatically.

## Part F — Test the infrastructure with InSpec (`labs/6`)

1. `cd labs/6-Testing-Infrastructure/azure-inspec-tests`
2. `inspec vendor .` to pull the `inspec-azure` dependency declared in `inspec.yml`.
3. `inspec exec . -t azure://<your-subscription-id>` and read through `controls/azure_aks_cluster.rb`, `azure_container_registry.rb`, `azure_key_vault.rb`, `azure_virtual_network.rb`, and `azure_application_gateway.rb` to see exactly what's asserted (e.g. AKS RBAC enabled, ACR SKU, Key Vault soft-delete).
4. Wire the same command into `labs/6-Testing-Infrastructure/pipelines/lab6pipeline.yaml` as a pipeline stage and view the InSpec report in Azure DevOps Test Results.

**Checkpoint:** the InSpec run reports all controls passing against your actual deployed resources — if any fail, it's telling you the Terraform-provisioned reality drifted from what the controls expect.

## Part G — Monitoring and alerting (`labs/7`)

1. In the Azure Portal, open Application Insights for the app and confirm live telemetry (the `Microsoft.ApplicationInsights.Kubernetes` package auto-detects the pod/node/cluster).
2. Configure an Availability Test per `2-Application-Insights-Configure-Availability-Test.md`.
3. Enable Container Insights on the AKS cluster (via the `oms_agent` addon already wired in `aks.tf`) and view logs/metrics in Log Analytics.

## Clean up

Tear down in this order to avoid dependency errors and stranded Azure costs:

1. `helm uninstall sampleapp`
2. `kubectl delete -f pipelines/scripts/aspnet.yaml` (if you used the raw-manifest path instead of Helm)
3. Run `terraform destroy -var-file="vars/production.tfvars"` from **lab 4's** `terraform/` directory first (it depends on and extends lab 2's state) — review the plan before confirming
4. Then `terraform destroy -var-file="production.tfvars"` from **lab 2's** `terraform/` directory
5. Manually verify in the Azure Portal that the AKS cluster, its auto-created node resource group, the ACR, Key Vault, and Application Insights resource are all gone
6. Delete the Terraform state storage account/container and the Azure AD admin group created in Part A if created solely for this lab
7. Delete the Azure DevOps service connection and pipelines if no longer needed

## Review Questions

1. `aks.tf` sets `role_based_access_control.azure_active_directory.managed = true` with an explicit `admin_group_object_ids`. What's the practical difference between this and AKS's older non-AAD-integrated RBAC, and why does binding admin access to an AD **group** (rather than individual users) matter operationally?
2. The lab 2/3/4 pipelines all set `trigger: none` and `pr: none`, meaning every run is manual — only lab 5 introduces automatic triggering. Why is it a deliberate design choice to keep `apply` manual-only during the infrastructure-building labs, and what changes in lab 5 to make it safe to automate?
3. `keyvault.tf` sets `purge_protection_enabled = false` alongside `soft_delete_retention_days = 7`. What's the actual risk this combination creates (hint: what can happen to a "soft-deleted" Key Vault if someone recreates a Key Vault with the same name before the retention period ends)?
4. The `values.yaml` documents that `secrets.yaml` "should NOT be committed to source control" and injected only at `helm install` time — yet the actual Application Insights instrumentation key is passed as a Terraform-managed value, not through this secrets mechanism. Trace where the instrumentation key actually flows in lab 4's pipeline (`AzureCLI@2` step) — is it protected the same way?
5. Why does the AKS module grant its kubelet identity `Virtual Machine Contributor` scoped to the **node resource group** specifically, rather than to the AKS resource group or the whole subscription? What would go wrong (or become overly permissive) with each of those alternatives?
6. The InSpec profile in lab 6 depends on `inspec-azure` pulled from the `main` branch tarball (`https://github.com/inspec/inspec-azure/archive/main.tar.gz`) rather than a pinned release version. What's the risk of testing your compliance controls against an unpinned, potentially-changing dependency, especially inside an automated pipeline gate?
