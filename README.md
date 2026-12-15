# Book Review App: Azure Infrastructure with Terraform

This project provisions the Azure infrastructure required for a three-tier Book Review application using Terraform. I built it to learn how to organize infrastructure into reusable Terraform modules and automate provisioning through Azure DevOps.

## Architecture

![Architecture diagram](images/architecture.png)

The frontend and backend run on separate Ubuntu VMs in the same public subnet. Each VM has its own public IP address. The backend connects to Azure MySQL Flexible Server through its public endpoint, with a firewall rule allowing the backend VM's public IP. In this setup, the database is outside the virtual network but within the same resource group.

Azure DevOps runs Terraform on a self-hosted agent to provision the infrastructure. Application deployment is handled separately using Ansible, with the Terraform outputs passed manually to the application repository.

## Tools

- **Terraform:** Infrastructure provisioning
- **Azure:** Cloud infrastructure
- **Azure DevOps:** Pipeline automation
- **MySQL:** Application database
- **GitHub:** Version control

## What Terraform creates

I organized the Terraform configurations into three modules under `terraform/modules/`:

| Module | Resources |
| --- | --- |
| Network | Virtual network, public subnet, network security group and subnet association |
| Compute | Frontend and backend Ubuntu VMs, network interfaces and static public IP addresses |
| Database | Azure MySQL Flexible Server, MySQL database and a firewall rule for the backend VM |

The root module creates the resource group and connects the three modules. The development environment uses the values in `terraform/envs/dev.tfvars`.

## Steps

1. Created an Ubuntu VM in Azure and registered it as a self-hosted agent in Azure DevOps. Installed Azure CLI and Terraform on the agent.
2. Created an Azure Resource Manager service connection using a service principal to authenticate the pipeline with Azure.
3. Uploaded the SSH public key (`id_rsa.pub`) to Azure DevOps Secure Files so the pipeline could copy it into the Terraform compute module.
4. Created the network, compute and database modules and connected them in the root Terraform configuration.
5. Connected this GitHub repository to Azure DevOps using the `azure-pipelines.yaml` file. The pipeline is configured to trigger when changes are pushed to the `main` branch.
6. Ran the infrastructure pipeline, which executes the following commands from the `terraform/` directory:

   ```bash
   terraform init -input=false
   terraform plan -input=false -var-file="envs/dev.tfvars"
   terraform apply -input=false -auto-approve -var-file="envs/dev.tfvars"
   ```

7. Verified the provisioned resources in the Azure Portal and collected the Terraform outputs: `frontend_public_ip`, `backend_public_ip` and `mysql_fqdn`.
8. Used these outputs to update the Ansible inventory and group variables in the separate application repository before running its deployment pipeline.

## Screenshots

### Terraform pipeline run

![Pipeline run](images/pipeline.png)

The infrastructure pipeline successfully provisioned 14 Azure resources.

### Azure resources

![Azure resources](images/azure-resources.png)

The resources created by Terraform, as shown in the Azure Portal.

### App in the browser

![App in the browser](images/app.png)

The Book Review application during the initial Azure deployment. I encountered a database connectivity issue at this stage and later got the application working successfully.

## A problem I fixed

When I first ran the infrastructure pipeline, it failed because Azure CLI was not installed on my self-hosted agent. After installing it and rerunning the job, I checked the Azure Portal and noticed that the resources had still not been created. I then installed Terraform on the agent and verified the installation.

During a subsequent run, I encountered an error while creating the MySQL Flexible Server. The pipeline logs showed that the server name was already in use. I changed the name in the Terraform configuration, committed the change and ran the pipeline again. This time, the infrastructure was created successfully.

## What I learned

- How to structure Terraform configurations using modules and pass outputs from one module to another.
- How to configure a self-hosted agent, a service connection and Secure Files in Azure DevOps.
- How to troubleshoot infrastructure provisioning failures using pipeline logs and verify the results in Azure.
- How to use Terraform outputs in a separate Ansible deployment pipeline. One improvement I would make is to automate this handoff instead of updating the Ansible files manually.

## Clean up

The Azure resources used for this project are no longer running.

For a new deployment, disable the automatic pipeline trigger before cleanup. Use the same Terraform state, Azure subscription and variable values used during provisioning. From the `terraform/` directory, run:

```bash
terraform init
terraform plan -destroy -var-file="envs/dev.tfvars"
terraform destroy -var-file="envs/dev.tfvars"
```

Review the destruction plan before confirming. The self-hosted agent VM was created separately, so delete it and its associated resources after the Terraform cleanup is complete. Check the Azure Portal for any remaining project resources, including disks and public IP addresses, to avoid unnecessary charges.

If the original Terraform state is unavailable, verify and delete the project's remaining resources through the Azure Portal instead. For a new deployment, supply credentials securely, use a unique MySQL server name and check the supported Azure resource and Terraform provider versions.
