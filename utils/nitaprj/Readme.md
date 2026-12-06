# NITA Project Utility (`nitaprj.sh`)

Use `nitaprj.sh` to create a project from the `jtaf-ansible` profile and
package it for NITA.

The following is an illustrative example. Replace the paths, project
name, devices, and configuration values with those as per your environment.


## Prerequisites

- Bash, Python 3.10 or later, Git, `zip`, and either `wget` or `curl`.
- HTTPS access to the GitHub repositories used in this example.
- A NITA installation to upload and run the resulting project.

## JTAF Ansible profile

This workflow generates an Ansible role from Junos YANG models and device XML
configurations, then packages the role and project variables for NITA.

### 1. Clone the NITA repository

Clone NITA repository and check that a local directory is created:

```
vishalc@vishalc-mbp new_jtaf % git clone https://github.com/Juniper/nita.git

vishalc@vishalc-mbp new_jtaf % ls -ltr
drwxr-xr-x  24 vishalc  staff    768 Nov 26 11:10 nita
```

### 2. Clone the junos-terraform repository (Optional)

To explain the installation and JTAF-Ansible role generation procedure as an example `junos-terraform` repository is being used here. Since this repository contains Junos YANG models, also it has XML configurations of a sample Data Centre.

```
vishalc@vishalc-mbp new_jtaf % git clone https://github.com/Juniper/junos-terraform.git

vishalc@vishalc-mbp new_jtaf % ls -ltr
drwxr-xr-x  24 vishalc  staff    768 Nov 26 11:10 nita
drwxr-xr-x  30 vishalc  staff    960 Nov 26 11:12 junos-terraform
```

### 3. Create a virtual environment

Create and activate a Python virtual environment, then install Junos-Terraform and YAML-to-Excel utilities. Keep the environment active for the remaining commands:

```
vishalc@vishalc-mbp new_jtaf % python3 -m venv venv

vishalc@vishalc-mbp new_jtaf % source venv/bin/activate

(venv) vishalc@vishalc-mbp new_jtaf % pip install https://github.com/Juniper/junos-terraform.git

(venv) vishalc@vishalc-mbp new_jtaf % pip install https://github.com/Juniper/nita-yaml-to-excel.git
```


### 4. Create the project

To create a project execute shell script `utils/nitaprj.sh` and provide project name as an argument to the script. Provide 'y' when script asks to create git repository.

In this example a project named `my-fabric` is being created


```
(venv) vishalc@vishalc-mbp new_jtaf % cd nita/utils/nitaprj
(venv) vishalc@vishalc-mbp nitaprj % ./nitaprj.sh create my-fabric
Creating project 'my-fabric' using profile 'jtaf-ansible'
Do you want to create a git repository? [y/n]: y
hint: Using 'master' as the name for the initial branch. This default branch name
hint: will change to "main" in Git 3.0. To configure the initial branch name
hint: to use in all of your new repositories, which will suppress this warning,
hint: call:
hint:
hint: 	git config --global init.defaultBranch <name>
hint:
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /Users/vishalc/new_jtaf/nita/utils/nitaprj/my-fabric/.git/
Empty project 'my-fabric' created
You can now edit the files in 'my-fabric'
You can run './nitaprj build' to build or test the project inside the project directory
Or
You can run './nitaprj.sh build my-fabric to build or test the project from current directory
```


### 5. Generate the role and variables

To generate JTAF-Ansible role and the respective variables, same shell script `utils/nitaprj.sh` has to be executed, but this time it has to be supplied with an argument `generate-role` along with the name of project created in step 4. The `generate-role` argument **MUST** be supplied with additional arguments that are as follows:

* `-p` - Path to all Junos YANG files
* `-x` - One or more device XML configuration files. They identify the configuration used to filter the schema and are also used to generate inventory and variables.
* `-t` -  Device type or role identifier, such as `vqfx`. The role is placed in `roles/<device-type>_role`
* `-v` - (optional) A YANG version label, such as `18.2R3`, printed by the wrapper

Syntax
```
./nitaprj.sh generate-role <projectname> \
  -p <yang-paths-and-files> -x <xml-config-files> -t <device-type> \
  [-v <yang-version>]
```
For the below example `junos-terraform` repository was cloned locally, highlighted in step 2, as it contains required Junos YANG files and sample Junos XML configurations for `vqfx` device type.

The generated trimmed schema is copied into the project's `configs` directory as either `trimmed_schema.json` or `trimmed_schema.json.gz`, depending on the installed `junos-terraform` version. The script passes that schema to `jtaf-xml2yaml`.

```
(venv) vishalc@vishalc-mbp nitaprj % ./nitaprj.sh generate-role my-fabric \
  -p ../../../junos-terraform/examples/yang/18.2/18.2R3/common \
     ../../../junos-terraform/examples/yang/18.2/18.2R3/junos-qfx/conf/*.yang \
  -x ../../../junos-terraform/examples/evpn-vxlan-dc/dc1/*{spine,leaf}*.xml ../../../junos-terraform/examples/evpn-vxlan-dc/dc2/*spine*.xml \
  -t vqfx \
  -v 18.2R3
```

### 6. Update Username and Password

Update `build/runtime.yaml` for the NETCONF connection settings required by your environment. Provide username and password for `netconf_user` and `netconf_passwd` variables.

```
netconf_user: "{{ lookup('ansible.builtin.env', 'ANSIBLE_NET_USERNAME') | default('<USER>', true) }}"

netconf_passwd: "{{ lookup('ansible.builtin.env', 'ANSIBLE_NET_PASSWORD') | default('<PASSWD>', true) }}"
```

### 7. Build the project

Build the project using `utils/nitaprj.sh` shell script by supplying `build` argument along with `<project-name>`. 

Syntax
```
./nitaprj.sh build <project-name>
```

The following example shows the build process of `my-fabric` project and the paths of the resulting files.

```
(venv) vishalc@vishalc-mbp nitaprj % ./nitaprj.sh build my-fabric
Building project 'my-fabric'
Building
Current directory is /Users/vishalc/new_jtaf/nita/utils/nitaprj/my-fabric
	zip warning: name not matched: # Files and directories to include in the NITA project archive.
	zip warning: name not matched: # Directories are included recursively.
  adding: ansible.cfg (deflated 32%)
  adding: build/ (stored 0%)
  adding: build/runtime.yaml (deflated 46%)
  adding: build/sites.yaml (deflated 50%)
  adding: build/commit.yaml (deflated 72%)
  adding: build.sh (deflated 57%)
  adding: configs/ (stored 0%)
  adding: configs/trimmed_schema.json.gz (stored 0%)
  adding: configs/.gitkeep (deflated 2%)
  adding: configs/empty_leaf_paths.json (deflated 67%)
  adding: create_ansible_job_k8s.py (deflated 62%)
  adding: enrich_variables.py (deflated 72%)
  adding: filter_plugins/ (stored 0%)
  adding: filter_plugins/.gitkeep (stored 0%)
  adding: filter_plugins/nita_management.py (deflated 76%)
  adding: filter_plugins/jtaf_filters.py (deflated 73%)
  adding: group_vars/ (stored 0%)
  adding: group_vars/vqfx_role_candidate3/ (stored 0%)
  adding: group_vars/vqfx_role_candidate3/all.yaml (deflated 66%)
  adding: group_vars/vqfx_role_candidate4/ (stored 0%)
  adding: group_vars/vqfx_role_candidate4/all.yaml (deflated 64%)
  adding: group_vars/vqfx_role_candidate5/ (stored 0%)
  adding: group_vars/vqfx_role_candidate5/all.yaml (deflated 54%)
  adding: group_vars/vqfx_role_candidate2/ (stored 0%)
  adding: group_vars/vqfx_role_candidate2/all.yaml (deflated 54%)
  adding: group_vars/registry.yaml (deflated 77%)
  adding: group_vars/vqfx_role_candidate17/ (stored 0%)
  adding: group_vars/vqfx_role_candidate17/all.yaml (deflated 68%)
  adding: group_vars/vqfx_role_candidate10/ (stored 0%)
  adding: group_vars/vqfx_role_candidate10/all.yaml (deflated 70%)
  adding: group_vars/vqfx_role_candidate11/ (stored 0%)
  adding: group_vars/vqfx_role_candidate11/all.yaml (deflated 54%)
  adding: group_vars/vqfx_role_candidate16/ (stored 0%)
  adding: group_vars/vqfx_role_candidate16/all.yaml (deflated 70%)
  adding: group_vars/vqfx_role_candidate9/ (stored 0%)
  adding: group_vars/vqfx_role_candidate9/all.yaml (deflated 63%)
  adding: group_vars/vqfx_role_candidate7/ (stored 0%)
  adding: group_vars/vqfx_role_candidate7/all.yaml (deflated 57%)
  adding: group_vars/vqfx_role_candidate1/ (stored 0%)
  adding: group_vars/vqfx_role_candidate1/all.yaml (deflated 54%)
  adding: group_vars/vqfx_role_candidate6/ (stored 0%)
  adding: group_vars/vqfx_role_candidate6/all.yaml (deflated 56%)
  adding: group_vars/vqfx_role_candidate8/ (stored 0%)
  adding: group_vars/vqfx_role_candidate8/all.yaml (deflated 76%)
  adding: group_vars/vqfx_role_candidate13/ (stored 0%)
  adding: group_vars/vqfx_role_candidate13/all.yaml (deflated 73%)
  adding: group_vars/vqfx_role_candidate14/ (stored 0%)
  adding: group_vars/vqfx_role_candidate14/all.yaml (deflated 78%)
  adding: group_vars/vqfx_role_candidate15/ (stored 0%)
  adding: group_vars/vqfx_role_candidate15/all.yaml (deflated 73%)
  adding: group_vars/vqfx_role_candidate12/ (stored 0%)
  adding: group_vars/vqfx_role_candidate12/all.yaml (deflated 56%)
  adding: group_vars/all.yaml (deflated 65%)
  adding: hosts (deflated 85%)
  adding: host_vars/ (stored 0%)
  adding: host_vars/dc1-spine1.yaml (deflated 77%)
  adding: host_vars/dc2-spine1.yaml (deflated 76%)
  adding: host_vars/dc1-borderleaf1.yaml (deflated 79%)
  adding: host_vars/dc1-leaf3.yaml (deflated 78%)
  adding: host_vars/.gitkeep (stored 0%)
  adding: host_vars/dc1-leaf2.yaml (deflated 75%)
  adding: host_vars/dc1-leaf1.yaml (deflated 76%)
  adding: host_vars/dc1-borderleaf2.yaml (deflated 79%)
  adding: host_vars/dc2-spine2.yaml (deflated 76%)
  adding: host_vars/dc1-spine2.yaml (deflated 77%)
  adding: manifest (deflated 35%)
  adding: make_etc_hosts.yaml (deflated 44%)
  adding: project.yaml (deflated 72%)
  adding: run_build.sh (deflated 51%)
  adding: roles/ (stored 0%)
  adding: roles/vqfx_role/ (stored 0%)
  adding: roles/vqfx_role/defaults/ (stored 0%)
  adding: roles/vqfx_role/defaults/main.yml (deflated 44%)
  adding: roles/vqfx_role/templates/ (stored 0%)
  adding: roles/vqfx_role/templates/template.j2 (deflated 91%)
  adding: roles/.gitkeep (stored 0%)
  adding: roles/vqfx_role/tasks/ (stored 0%)
  adding: roles/vqfx_role/tasks/main.yml (deflated 66%)
  adding: my-fabric.xlsx (deflated 6%)
Build completed. Project file is /Users/vishalc/new_jtaf/nita/utils/nitaprj/my-fabric/my-fabric.zip
           Variable xlsx file is /Users/vishalc/new_jtaf/nita/utils/nitaprj/my-fabric/my-fabric.xlsx
Warning: The data within my-fabric.zip may contain sensitive information like password etc

```

The command produces `my-fabric/my-fabric.zip` and `my-fabric/my-fabric.xlsx`. It packages the manifest entries, including the generated workbook, and generates the workbook from YAML files under `group_vars` and `host_vars`, excluding `registry.yaml`. The archive includes `hosts`, `group_vars`, and `host_vars` recursively, except `group_vars/env.y*` files are excluded. Existing output files are moved to `.bak` files.

The build prints a warning after completion: `The data within my-fabric.zip may contain sensitive information like password etc`. Review the archive before sharing it.

### 7. Use NITA Webapp

Follow [NITA-WEBAPP](https://github.com/vishalchainani/nita-webapp#nita-web-application-2610) on how to access NITA Webapp.

1. In the NITA web application, select `Network Types` from the left menu then click `Upload Zip` button to add the `<project-name>.zip` generated in preceding step. Below example shows addition of `my-fabric` project in NITA webapp.

   ![Add a network type](../../docs/images/demo/demo_jtaf_anisble_adding_network_type.png)

2. From the left menu navigate to `Networks` and click on `Add Network` button. Fill in the fields `Name` and `Description` provided in `New Network`. Select the `Network Type` from the drop menu which would be the `<project-name>`, and upload the `hosts` file from the created project folder. Then click on `Create` button.
![Add Networks](../../docs/images/demo/demo_jtaf_ansible_add_networks.png)

   ![Network Success](../../docs/images/demo/demo_jtaf_ansible_networks_success.png)


3. Once the `Network` is successfully created it is displayed in a row on the Networks page. It provides few buttons when hovered over the newly created network. Click on `Workbook` button.
![Workbook option](../../docs/images/demo/demo_jtaf_ansible_networks_added.png)

4. From the newly created network page click on `Upload Workbook` button and select the spreadsheet `<project-name>.xlsx` created by `nitaprj.sh` shell script in step 3. In below example `my-fabric.xlsx` is uploaded.
![Add workbook](../../docs/images/demo/demo_jtaf_ansible_add_workbook.png)

5. Go to `Actions` menu within the same page, the click `Run` button of row `Build (apply JTAF roles)`.
![JTAF Build successful](../../docs/images/demo/demo_jtaf_ansible_build_successful.png)



For the NITA interface workflow, see [NITA examples](../../docs/nita-examples.md).
