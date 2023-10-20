
Terraform is an IaC tool used to create and change your virtual infrastructure. Custodian team uses Terraform for testing policies. Creation of a Terraform code will require you to follow the procedure and general rules introduced below.

---

## Table of Contents
1. [Pre-requisites](#pre-requisites)  
    1.1. [Create folders](#create-folders)  
    1.2 [Green/Red folder structure](#greenred-folder-structure)  
2. [Rules for Terraform code creation](#rules-for-terraform-code-creation)  
  2.1. [Split terraform resources by service into separate files](#split-terraform-resources-by-service-into-separate-files)  
  2.2. [Content of "provider.tf" file](#content-of-providertf-file)  
  2.3. [Content of "variables.tf" file](#content-of-variablestf-file)  
  2.4. [Content of "terraform.tfvars" file](#content-of-terraformtfvars-file)  
  2.5. [A "resource" block name](#a-resource-block-name)  
  2.6. [Value of the argument "Name"](#value-of-the-argument-name)  
  2.7. [Tags](#tags)  
  2.8. [Instances AMI](#instances-ami)  
  2.9. [Random password generation](#random-password-generation)  
3. [Terraform language style conventions](#terraform-language-style-conventions)  
4. [OpenStack provider versioning](#openstack-provider-versioning)  
5. [Terraform basic tutorials](#terraform-basic-tutorials)

---

## Pre-requisites


> :information_source: **Note**: 
> For testing purposes we use [DevStack](https://docs.openstack.org/devstack/latest/).
> To run terraform scripts, we use:
> * project_name: *demo*
> * user_domain_id: *default*
> * username: *admin*
> * identity_api_version: *'3'*
> * volume_api_version: *'3'*

### Create folders

Before you start writing a code, you need to create the necessary folders.

Perform the following steps:

1\. In the local branch, in the folder "**terraform**", create a general folder with the name of the policy, e.g., `"ecc-openstack-000-example_policy"`.

2\. In this folder, create three other folders:

*   Folder with <span style="color: green;">"green"</span> infrastructure – name: `"green"`
*   Folder with <span style="color: red;">"red"</span> infrastructure – name: `“red”`

This should look something like this:

![image](images/folder_structure.png)

> :information_source: **Note**: 
> In some cases, <span style="color: red;">red</span> or <span style="color: green;">green</span> infrastructure building is not possible. 

###  Green/Red folder structure

Green and red infrastructure folders have the same structure:

*   Resources that will be created;
*   Default variables (variables.tf);
*   Terraform vars (terraform.tfvars);
*   Provider configuration for connecting with OpenStack account (provider.tf).

For example:

![image](images/file_structure.png)


## Rules for Terraform code creation


### Split terraform resources by service into separate files  

If you have a script with multiple resources, it is recommended to create separate files for the main of them.  
For example, it will be easier for understanding to have separate files containing information about the network (_network.tf_), Keystone configuration (_identity.tf_), etc.

### Content of "provider.tf" file

(More information about provider versioning in [OpenStack provider versioning](#openstack-provider-versioning))

```terraform
terraform {
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1"
    }
  }
}

provider "openstack" {
  cloud       = var.profile
  tenant_name = var.project_name
}
```

### Content of "variables.tf" file  

```terraform
variable "profile" {
  type        = string
  description = "Profile name configured before running apply"
}

variable "project_name" {
  type        = string
  description = "Project name configured before running apply"
}
```

### Content of "terraform.tfvars" file  

```terraform
profile      = "c7n"
project_name = "demo"
```

### A "resource" block name

The "resource" block name should be assigned according to the recommendations below:

*   If the resource module creates a **single resource** of a specific service, the resource name should be `this` :

```terraform
resource "openstack_identity_user_v3" "this" {
  # ... remaining arguments omitted
}
```

*   If you have **multiple resources** of a specific service, then more descriptive names should be assigned: `private`, `public`, or `main` :

```terraform
resource "openstack_networking_network_v2" "public" {
  # ... remaining arguments omitted
}
```

*   If you have **multiple resources but with the same or similar configurations**, their functionality should be described in a comment before the resource name. You can also name them `volume1`, `volume2`:

```terraform
# resource description
resource "openstack_identity_user_v3" "user1" {
  # ... remaining arguments omitted
}
```

### Value of the argument "Name"

Value of the argument "Name" must include:

*   Rule ID;
*   Resource description;
*   Infrastructure identification: `"green"` or `"red"`.

For example:

```terraform
resource "openstack_blockstorage_volume_v3" "this" {
  name = "002-volume-green"
  ...
}
```

If the name cannot include a symbol `"-"` or be started with numbers and should look as follows:

```terraform
resource "resource" "this" {
  bucket = "resource_000_green"
}

resource "resource" "this" {
  name = "000resourcegreen"
   # ... remaining arguments omitted
}
```

### Tags

Tags should contain the **rule name** and **compliance status** - "green" or "red".
Not all resources have `tags` property, instead you can use `description` property, if it is also not available for a resource use `metadata`.

Example with `tags`:
```terraform
resource "resource" "this" {
  name = "000_resource_green"

  # ... remaining arguments omitted

  tags = [
    "CustodianRule = ecc-openstack-000-example_policy",
    "ComplianceStatus = Green"
  ]
}
```
  
Example with `description`:
```terraform
resource "resource" "this" {
  name = "000_resource_green"

  # ... remaining arguments omitted

  description = <<EOT
CustodianRule = ecc-openstack-000-example_policy
ComplianceStatus = Green
EOT
}
```

Example with `metadata`:
```terraform
resource "resource" "this" {
  name = "000_resource_green"

  # ... remaining arguments omitted

  metadata = {
    "CustodianRule"    = "ecc-openstack-000-example_policy"
    "ComplianceStatus" = "Green"
  }
}
```

**Tags**, as well as meta-arguments "**depends_on**" and "**lifecycle**", should be separated by a single empty line:

```terraform
resource "resource" "this" {
  name = "000_resource_green"

  # ... remaining arguments omitted

  tags = {
   CustodianRule    = "ecc-openstack-000-example_policy"
   ComplianceStatus = "Green"
  }

 depends_on = {
      ...
  }

  lifecycle = {
      ...
  }
}
```

### Instances AMI

Instances should be specified as follows:

```terraform
resource "openstack_compute_instance_v2" "this" {
  image_id        = data.openstack_images_image_ids_v2.this.ids[0]
  flavor_id       = data.openstack_compute_flavor_v2.this.id
# ... remaining arguments omitted
}  

data "openstack_images_image_ids_v2" "this" {
  name_regex = "^cirros-.*-x86_64-disk"
  sort       = "updated_at"
}

data "openstack_compute_flavor_v2" "this" {
  vcpus     = 1
  ram       = 256
  disk      = 1
  is_public = true
}
```


### Random password generation

All passwords (IDs where possible) should be randomly generated:

```terraform
resource "random_password" "this" {
  length           = 12
  special          = true
  number           = true
  override_special = "!#$%\*()-_=+[]{}:?"
}

resource "openstack_compute_instance_v2" "this" {
  # ... remaining arguments omitted
 admin_pass = random_password.this.result
}
```

## Terraform language style conventions

The `terraform fmt` command is used to rewrite Terraform configuration files to a canonical format and style. This command applies a subset of [Terraform language style conventions](https://www.terraform.io/docs/language/syntax/style.html), along with other minor adjustments for readability.

The canonical format may change in minor ways between Terraform versions, so after upgrading Terraform, it is recommended to proactively run `terraform fmt` on modules.

## OpenStack provider versioning

OpenStack provider has **MAJOR** versions (1, 2, 3, 4) and **MINOR** (1.49, 1.52.1, etc.). The latest major version of OpenStack provider should be used in "_**provider.tf**_".

If terraform stopped working with the update of the MINOR version for example: MAJOR version - 4 is used at this moment and terraform stopped working after the release of the new minor version, for example, 4.5. In this case, provider version should be changed to the old **minor** version on which it still works, for example (4.1.0).

In case of a **new MAJOR version release**, all terraform files must be checked and updated to the new MAJOR version of the provider.

:warning: In order to keep track of the latest versions of OpenStack Provider, please use the following link [CHANGELOG](https://github.com/terraform-provider-openstack/terraform-provider-openstack/blob/main/CHANGELOG.md).

## Terraform basic tutorials

*   **[https://learn.hashicorp.com/terraform](https://learn.hashicorp.com/terraform)**
*   **[https://cloud.google.com/docs/terraform](https://cloud.google.com/docs/terraform)**
*   **[https://docs.microsoft.com/en-us/azure/developer/terraform/overview](https://docs.microsoft.com/en-us/azure/developer/terraform/overview)**