# NITA Project Utility (`nitaprj.sh`)

Use `nitaprj.sh` to create a project from the `jtaf-ansible` profile and
package it for NITA.

The following is an illustrative example. Replace the paths, project
name, devices, and configuration values with those as per your environment.


## Prerequisites

- Bash, Python 3.9 or later, Git, `zip`, and either `wget` or `curl`.
- SSH access to the GitHub repositories used in this example.
- A NITA installation to upload and run the resulting project.

## JTAF Ansible profile

This workflow generates an Ansible role from Junos YANG models and device XML
configurations, then packages the role and project variables for NITA.

### 1. Clone the NITA repository

Clone NITA repository and check that a local directory is created:

```
vishalc@vishalc-mbp new_jtaf % git clone git@github.com:Juniper/nita.git

vishalc@vishalc-mbp new_jtaf % ls -ltr
drwxr-xr-x  24 vishalc  staff    768 Nov 26 11:10 nita
```

### 2. Clone the junos-terraform repository (Optional)

To explain the installation and JTAF-Ansible role generation procedure as an example `junos-terraform` repository is being used here. Since this repository contains Junos YANF models, also it has XML configurations of a sample Data Centre.

```
vishalc@vishalc-mbp new_jtaf % git clone git@github.com:Juniper/junos-terraform.git

vishalc@vishalc-mbp new_jtaf % ls -ltr
drwxr-xr-x  24 vishalc  staff    768 Nov 26 11:10 nita
drwxr-xr-x  30 vishalc  staff    960 Nov 26 11:12 junos-terraform
```

### 3. Create a virtual environment

Create and activate a Python virtual environment, then install Junos-Terraform and YAML-to-Excel utility. Keep the environment active for the remaining commands:

```
vishalc@vishalc-mbp new_jtaf % python3 -m venv venv

vishalc@vishalc-mbp new_jtaf % source venv/bin/activate

(venv) vishalc@vishalc-mbp new_jtaf % pip install git+ssh://git@github.com/Juniper/junos-terraform.git

(venv) vishalc@vishalc-mbp new_jtaf % pip install git+ssh://git@github.com/Juniper/nita-yaml-to-excel.git
```


### 4. Create the project

To create a project execute shell script `utils/nitaprj.sh` and provide project name as an argument to the script. Provide 'y' when script asks to create git repository.

In this example project named `my-fabric` is being created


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
* `-x` - One or more device XML configuration files. They identify the configuration used to filter the schema and are also used to generate inventory and variables. Supply XML for the same device type
* `-t` -  Device type or role identifier, such as `vqfx`. The role is placed in `roles/<device-type>_role`
* `-v` - (optional) A YANG version label, such as `18.2R3`, printed by the wrapper

Syntax
```
./nitaprj.sh generate-role <projectname> \
  -p <yang-paths-and-files> -x <xml-config-files> -t <device-type> \
  [-v <yang-version>]
```
For the example below `junos-terraform` repository was cloned locally, as highlighted in step 2, as it contains required Junos YANG files and sample Junos XML configurations for `vqfx` device type.


```
(venv) vishalc@vishalc-mbp nitaprj % ./nitaprj.sh generate-role my-fabric \
  -p ../../../junos-terraform/examples/yang/18.2/18.2R3/common \
     ../../../junos-terraform/examples/yang/18.2/18.2R3/junos-qfx/conf/*.yang \
  -x ../../../junos-terraform/examples/evpn-vxlan-dc/dc1/*{spine,leaf}*.xml ../../../junos-terraform/examples/evpn-vxlan-dc/dc2/*spine*.xml \
  -t vqfx \
  -v 18.2R3
```

### 6. Review the project and build it

1. Review `my-fabric/hosts`, `group_vars/`, and `host_vars/` for the expected
   devices, management addresses, and configuration values.
2. Review `my-fabric/build/sites.yaml`, the generated role, and `project.yaml`.
   Check `build/runtime.yaml` for the NETCONF connection settings required by
   your environment. The profile contains lab credential defaults; supply
   appropriate credentials securely rather than committing them to the project.

3. Check `my-fabric/manifest` and add any additional files or directories that
   your project needs in its archive.
4. Build the project from `utils/nitaprj`. The following example shows the
   archive entries and the paths of the resulting files:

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
  adding: configs/.gitkeep (deflated 2%)
  adding: create_ansible_job_k8s.py (deflated 62%)
  adding: enrich_variables.py (deflated 72%)
  adding: filter_plugins/ (stored 0%)
  adding: filter_plugins/.gitkeep (stored 0%)
  adding: filter_plugins/nita_management.py (deflated 76%)
  adding: filter_plugins/jtaf_filters.py (deflated 73%)
  adding: group_vars/ (stored 0%)
  adding: group_vars/all.yaml (stored 0%)
  adding: hosts (deflated 11%)
  adding: host_vars/ (stored 0%)
  adding: host_vars/.gitkeep (stored 0%)
  adding: manifest (deflated 36%)
  adding: make_etc_hosts.yaml (deflated 44%)
  adding: project.yaml (deflated 72%)
  adding: run_build.sh (deflated 51%)
  adding: roles/ (stored 0%)
  adding: roles/vqfx_role/ (stored 0%)
  adding: roles/vqfx_role/tasks/ (stored 0%)
  adding: roles/vqfx_role/tasks/main.yml (deflated 66%)
  adding: roles/vqfx_role/defaults/main.yml (deflated 44%)
  adding: roles/vqfx_role/templates/ (stored 0%)
  adding: roles/.gitkeep (stored 0%)
  adding: roles/vqfx_role/defaults/ (stored 0%)
  adding: roles/vqfx_role/templates/template.j2 (deflated 91%)
Build completed. Project file is /Users/vishalc/new_jtaf/nita/utils/nitaprj/my-fabric/my-fabric.zip
           Variable xlsx file is /Users/vishalc/new_jtaf/nita/utils/nitaprj/my-fabric/my-fabric.xlsx

```

The command produces `my-fabric/my-fabric.zip` and
`my-fabric/my-fabric.xlsx`. It packages the manifest entries and generates the
workbook from YAML files under `group_vars` and `host_vars`, excluding
`registry.yaml`. Existing output files are moved to `.bak` files.

### 7. Use the project in NITA

1. In the NITA web application, add the ZIP as a network type.
2. Add a network using that network type and the project's `hosts` file.
3. Import the generated XLSX workbook into the network configuration. Review
   the configuration and device connectivity before triggering a build.
4. Run the appropriate project action in NITA. Packaging with `nitaprj.sh build`
   does not itself deploy configuration to devices.

For the NITA interface workflow, see [NITA examples](../../docs/nita-examples.md).

## Commands from inside a project

Each created project contains a `nitaprj` symlink. From inside the project,
omit the project name when generating a role or building:

```bash
cd /path/to/nita/utils/nitaprj/my-fabric
./nitaprj generate-role -p <yang-paths-and-files> -x <xml-config-files> -t <device-type>
./nitaprj build
```

Replace the placeholders with actual arguments. Paths passed to `generate-role`
are resolved from the current directory. The `create` command is available only
outside a project; use `./nitaprj.sh version` to display the utility version.

## License

See individual files for license information. The profile and scripts
are licensed under the Apache 2.0 License.
