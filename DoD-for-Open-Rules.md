
\* DoD (Definition of Done)

---
## Table of Contents
1. [Create Terraform script](#create-terraform-script)  
2. [Create static rule](#create-static-rule)
---


## Create Terraform script

In order to test the rules, we create two infrastructures using Terraform – **<span style="color: red;">red</span>** and **<span style="color: green;">green</span>**.
The **<span style="color: green;">green</span>** one is used to check that rule returns **0 resources**, when there are no resources that violate the rule. There can be **several green infrastructures** to check each case that can happen when we use our rules to scan customers' cloud infrastructure.  
The **<span style="color: red;">red</span>** one is used to check that rule returns **1 resource**, when there is a resource that violates the rule. There can be **several red infrastructures** to check each case that can happen when we use our rules to scan customers' cloud infrastructure.  

These terraform scripts must be written in accordance with this guide – [Terraform - Guide](https://github.com/epam/ecc-openstack-rulepack/wiki/Terraform-Guide-OpenStack).
You should add comments to scripts if some steps must be done manually, or if you think these comments can help others to run terraform infrastructure successfully as it was designed. 

> :warning: **Warning**:
    Before applying terraform, you must **check the** **cost** of resources that you are creating.  
    Use the **cheapest configuration** for resources that you create and do not forget to **shut them down** when you no longer need them.  
    Sometimes they can be expensive and you should work quickly to avoid spending a lot of money. In this case, it's better to prepare a rule and test file in advance.

## Create static rule

Rules name convention - see [here](https://github.com/epam/ecc-openstack-rulepack/wiki/Rules-name-convention-openstack)

A policy should have the following format:

```yaml
policies:
  - name: ecc-[cloud]-[id]-[rule_name]
    comment: 'xxxxxxxxxxxx'
    description: |
      [Policy description in case a resource(-s) found]     
    resource: [cloud].[resource_name]
    filters:
      ...
```
<details>
<summary>Click here to expand an example...</summary>
<br/>

```yaml  
policies:
  - name: ecc-openstack-001-instance_has_default_sg_attached
    comment: '040042022000'
    description: |
      Instances have default security group attached
    resource: openstack.server
    filters:
      ...
```
</details>
<br/>

**Check that rule works.** Deploy <span style="color: green;">green</span> and <span style="color: red;">red</span> terraform infrastructure and run a rule.
