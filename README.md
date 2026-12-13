# Tournament-Hall Local Infrastructure

This repository contains the infrastructure-as-code and supporting configuration needed to run the [Tournament-Hall](https://github.com/Team-3-Softserve-Academy/TournamentHall) application locally using Vagrant, Packer, Ansible, and Jenkins.

## Project Layout

```text
.
├── ansible/        # Playbook and roles for provisioning and configuring the VMs
├── jenkins/        # Vagrantfile and setup files for the local Jenkins controller VM
├── packer/         # Templates for building the base golden image and service-specific Vagrant boxes
├── Jenkinsfile     # CI/CD pipeline definition that automates Ansible provisioning
└── Vagrantfile     # Multi-machine Vagrant configuration for the local application environment
```

## Prerequisites

Before launching the project locally, ensure you have the following software installed on your system:

* [VirtualBox](https://www.virtualbox.org/)
* [Vagrant](https://www.vagrantup.com/)
* [Packer](https://www.packer.io/)

You will also need a pair of private SSH keys and an Ansible Vault password provided by a team member:

* **Vagrant SSH key** (for Vagrant to access and manage the VMs)
* **Ansible SSH key** (for Jenkins/Ansible to provision the VMs)
* **Ansible Vault password** (for decrypting `vault.yaml` files containing secret values)

## Launching the Project Locally

### 1. Configure SSH Keys

1. Place the Vagrant private key inside your `~/.ssh/` directory and name it `tournament-hall-vagrant`.
2. Restrict the file permissions so SSH accepts the key:

   ```bash
   chmod 400 ~/.ssh/tournament-hall-vagrant
   ```

### 2. Build and Import Vagrant Boxes

To launch the virtual machines, you must first build a set of custom Packer images.

1. Navigate to the `packer/` directory:

   ```bash
   cd packer
   ```
2. Initialize and build the base golden image that all other images rely on. *(Note: This build process can take up to 30 minutes—do not interrupt it.)*

   ```bash
   packer init golden-image.pkr.hcl
   packer build golden-image.pkr.hcl
   ```
3. Once the golden image finishes building, build the remaining service boxes:

   ```bash
   packer build app-box.pkr.hcl
   packer build consul-box.pkr.hcl
   packer build nginx-box.pkr.hcl
   packer build storage-box.pkr.hcl
   ```
4. Verify that a new `boxes/` directory has been generated containing the `.box` files, then import them into Vagrant:

   ```bash
   vagrant box add app boxes/app.box
   vagrant box add consul boxes/consul.box
   vagrant box add nginx boxes/nginx.box
   vagrant box add database boxes/database.box
   ```

### 3. Spin Up the Application VMs

1. Return to the project root directory and launch the virtual machines:

   ```bash
   cd ..
   vagrant up
   ```

   *At this stage, the VMs are running with base images and will remain unconfigured until provisioned via Jenkins and Ansible.*

## Configuring Jenkins & Ansible

### 1. Start the Jenkins VM

1. Navigate to the `jenkins` directory and start the controller VM:

   ```bash
   cd jenkins
   vagrant up
   ```

### 2. Unlock Jenkins

1. Open <http://192.168.56.252:8080> in your browser.
2. Retrieve the initial administrator password from the VM:

   ```bash
   vagrant ssh jenkins -c "sudo cat /var/lib/jenkins/secrets/initialAdminPassword"
   ```
3. Paste the password into the web UI, click **Install suggested plugins**, and create your admin user.

### 3. Install and Configure the Ansible Plugin

1. Navigate to **Manage Jenkins** -> **Plugins** -> **Available plugins**, search for **Ansible**, and install it.
2. Navigate to **Manage Jenkins** -> **Tools** -> **Ansible installations** and click **Add Ansible**:
   * **Name:** `ansible`
   * **Path to ansible executables directory:** `/usr/bin`
3. Click **Save**.

### 4. Add SSH Credentials

1. Navigate to **Manage Jenkins** -> **Credentials** -> **System** -> **Global credentials** and click **Add Credentials**.
2. Configure the credential with the following details:
   * **Kind:** SSH Username with private key
   * **ID:** `ansible-ssh-key`
   * **Username:** `ansible`
   * **Private Key:** Select **Enter directly** and paste the Ansible private key (matching the public key baked into the golden image).
3. Click **Create**.

### 5. Add Ansible Vault Password Credential
1. Navigate to **Manage Jenkins** -> **Credentials** -> **System** -> **Global credentials** and click **Add Credentials**.
2. Configure the credential with the following details:
   * **Kind:** Secret text
   * **ID:** `ansible-vault-password`
   * **Secret**: Enter the Ansible Vault password
3. Click **Create**.

### 6. Create and Run the Pipeline Job

1. From the Jenkins dashboard, click **New Item**, enter a job name, select **Pipeline**, and click **OK**.
2. Scroll to the **Pipeline** section and configure it as follows:
   * **Definition:** Pipeline script from SCM
   * **SCM:** Git
   * **Repository URL:** `https://github.com/Team-3-Softserve-Academy/TournamentHall-Local.git`
   * **Branch Specifier:** `*/main`
   * **Script Path:** `Jenkinsfile`
3. Click **Save**, then click **Build Now** to provision the VMs.

## Accessing the Application

Once the Jenkins pipeline completes successfully, open your browser and visit the local application at: **<http://192.168.56.2:8080>**