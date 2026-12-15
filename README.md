# Book Review App: Azure Infrastructure with Terraform

This project provisions the Azure infrastructure required for a three-tier Book Review application using Terraform.

I built it to learn how to organize infrastructure into reusable Terraform modules and automate provisioning through Azure DevOps.

---

## Architecture

![Architecture diagram](images/architecture-diagram.png)

### Infrastructure

The frontend and backend run on separate Ubuntu VMs in the same public subnet. Each VM has its own public IP address.

The backend connects to Azure MySQL Flexible Server through its public endpoint, with a firewall rule allowing the backend VM's public IP.

In this setup, the database is provisioned within the same resource group without VNet integration.

### Provisioning Workflow

Azure DevOps runs Terraform on a self-hosted agent to provision the infrastructure.

Application deployment is handled separately using Ansible, with the Terraform outputs passed manually to the application repository.

---

## Tools

| Tool | Purpose |
| --- | --- |
| Terraform | Infrastructure provisioning |
| Azure | Cloud infrastructure |
| Azure DevOps | Pipeline automation |
| MySQL | Application database |
| GitHub | Version control |

---

## What Terraform creates

I organized the Terraform configurations into three modules under `terraform/modules/`:

| Module | Resources |
| --- | --- |
| Network | Virtual network, public subnet, network security group and subnet association |
| Compute | Frontend and backend Ubuntu VMs, network interfaces and static public IP addresses |
| Database | Azure MySQL Flexible Server, MySQL database and a firewall rule for the backend VM |

The root module creates the resource group and connects the three modules.

The development environment uses the values defined in `terraform/envs/dev.tfvars`.

---

## Steps

1. **Set up a self-hosted agent**

   Created an Ubuntu VM in Azure and registered it as a self-hosted agent in Azure DevOps. Installed Azure CLI and Terraform on the agent.

2. **Configure Azure authentication**

   Created an Azure Resource Manager service connection using a service principal to authenticate the pipeline with Azure.

3. **Configure SSH access**

   Uploaded the SSH public key (`id_rsa.pub`) to Azure DevOps Secure Files so the pipeline could copy it into the Terraform compute module.

4. **Create Terraform configurations**

   Created the network, compute and database modules and connected them in the root Terraform configuration.

5. **Configure the infrastructure pipeline**

   Connected this GitHub repository to Azure DevOps using the `azure-pipelines.yaml` file.

   The pipeline is configured to trigger when changes are pushed to the `main` branch.

6. **Run the infrastructure pipeline**

   The pipeline executes the following commands from the `terraform/` directory:

   ```bash
   terraform init -input=false
   terraform plan -input=false -var-file="envs/dev.tfvars"
   terraform apply -input=false -auto-approve -var-file="envs/dev.tfvars"
   ```

7. **Verify the infrastructure**

   Verified the provisioned resources in the Azure Portal and collected the following Terraform outputs:

   - `frontend_public_ip`
   - `backend_public_ip`
   - `mysql_fqdn`

8. **Prepare for application deployment**

   Used these outputs to update the Ansible inventory and group variables in the separate application repository before running its deployment pipeline.

---

## Screenshots

### Terraform pipeline run

![Pipeline run](images/pipeline.png)

The infrastructure pipeline successfully provisioned 14 Azure resources.

<br>

### Azure resources

![Azure resources](images/azure-resources.png)

The resources created by Terraform, as shown in the Azure Portal.

<br>

### App in the browser

![App in the browser](images/book-review-app.png)

The Book Review application accessed through the frontend VM's public IP address.

## Demo

The following video demonstrates the Book Review application
running on the Azure infrastructure provisioned using Terraform.

[Watch the application demo](https://drive.google.com/file/d/1pu9KSBdJ0B2Hdndr3npx23JPWFR07Avv/view?usp=sharing)

---

## A problem I fixed

While provisioning the infrastructure, I encountered an error when creating the Azure MySQL Flexible Server.

After reviewing the pipeline logs, I identified that the server name was already in use.

![MySQL server naming conflict](images/mysql-naming-error.png)

Azure requires MySQL Flexible Server names to be globally unique because the server name is used as part of its DNS hostname.

I updated the server name in the Terraform configuration and pushed the changes to GitHub.

The pipeline ran again and successfully provisioned the infrastructure.

---

## What I learned

- How to structure Terraform configurations using modules and pass outputs from one module to another.

- How to configure a self-hosted agent, a service connection and Secure Files in Azure DevOps.

- How to troubleshoot infrastructure provisioning failures using pipeline logs and verify the results in Azure.

- How to use Terraform outputs in a separate Ansible deployment pipeline.

One improvement I would make is to automate the handoff between the infrastructure and application pipelines instead of updating the Ansible files manually.

---

## Clean up

The Azure resources used for this project are no longer running.

For a new deployment, follow the steps below to avoid unnecessary Azure charges.

### 1. Prepare for cleanup

- Disable the automatic pipeline trigger.
- Use the same Terraform state, Azure subscription and variable values used during provisioning.

### 2. Destroy the infrastructure

From the `terraform/` directory, run:

```bash
terraform init
terraform plan -destroy -var-file="envs/dev.tfvars"
terraform destroy -var-file="envs/dev.tfvars"
```

Review the destruction plan before confirming.

### 3. Remove the self-hosted agent

The self-hosted agent VM was created separately, so delete it and its associated resources after the Terraform cleanup is complete.

### 4. Verify resource deletion

Check the Azure Portal for any remaining project resources, including disks and public IP addresses, to avoid unnecessary charges.

If the original Terraform state is unavailable, verify and delete the project's remaining resources through the Azure Portal instead.

> **Note:** For a new deployment, supply credentials securely, use a unique MySQL server name and check the supported Azure resource and Terraform provider versions.
