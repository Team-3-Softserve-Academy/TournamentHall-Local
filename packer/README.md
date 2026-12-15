# Packer - Vagrant Boxes

## Purpose

This directory contains packer files for building minimal, optimized vagrant boxes for local development of the TournamentHall infrastructure.

Custom boxes are based on `ubuntu-server-minimal`, remove unnecessary background services, and pre-install target application dependencies. This reduces CPU and RAM usage.
---

## Requirements

Before running Packer commands, ensure the following requirements are met:

### 1. Install Required Tools

Install the following tools for your operating system (Linux, macOS, or Windows):

- **HashiCorp Packer** - follow the guide https://developer.hashicorp.com/packer/install.
- **HashiCorp Vagrant** - follow the guide https://developer.hashicorp.com/vagrant/install.

---

## Key Parameters

**`iso_url`**
URL of the base ISO, used to build `golden-image`.

**`http_directory`**
Path to the Ubuntu autoinstall directory (`packer/vagrant/http/golden-image/http`) that should contain `user-data` and `user-meta` files.

**`source_path`**
Path to the built Golden Image OVF.

**`ssh_username` & `ssh_private_key_file`**
SSH credentials that packer uses during builds.

**`headless`**
Set to `true` to run VirtualBox builds in the background, or `false` to open the VirtualBox GUI window and watch installation progress.

---

## Usage

### 1. Build the Golden Image

```bash
packer init packer/vagrant/golden-image.pkr.hcl
packer build packer/vagrant/golden-image.pkr.hcl
```

### 2. Build Role Boxes

```bash
packer init packer/vagrant/app-box.pkr.hcl
packer build packer/vagrant/app-box.pkr.hcl

packer init packer/vagrant/nginx-box.pkr.hcl
packer build packer/vagrant/nginx-box.pkr.hcl

packer init packer/vagrant/consul-box.pkr.hcl
packer build packer/vagrant/consul-box.pkr.hcl

packer init packer/vagrant/database-box.pkr.hcl
packer build packer/vagrant/database-box.pkr.hcl
```

Each build outputs a `.box` file into the `boxes/` directory.

### 3. Deploy Boxes to Local Vagrant Infrastructure

1. Register the built `.box` files in Vagrant

```bash
vagrant box add --force --name app      boxes/app.box
vagrant box add --force --name nginx    boxes/nginx.box
vagrant box add --force --name database boxes/database.box
vagrant box add --force --name consul   boxes/consul.box
```

2. Start the local VMs:

```bash
vagrant up
```

3. Run Ansible provisioning (`ansible-playbook site.yaml` inside `ansible/`) to configure services and deploy the application.