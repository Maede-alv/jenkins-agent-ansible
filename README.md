# Jenkins Agent Automation with Ansible

This repository automates the installation and configuration of **Jenkins Swarm agents** using Ansible. It provisions agents that connect to a Jenkins master and are managed as systemd services, ensuring persistence and reliability.

---

## Workflow

```mermaid
graph LR
    A[Master Receives Job] --> B{Requires Label?}
    B -->|Yes| C[Match Agent Labels]
    B -->|No| D[All Agents Eligible]
    C --> E{Agent Online?}
    D --> E
    E -->|No| F[Queue Job]
    E -->|Yes| G{Executor Free?}
    G -->|No| F
    G -->|Yes| H[Assign Job]
    H --> I[Run Build]
    classDef master fill:#f4b400,stroke:#333,stroke-width:2px,color:#fff
    classDef decision fill:#0288d1,stroke:#333,stroke-width:2px,color:#fff
    classDef action fill:#4caf50,stroke:#333,stroke-width:2px,color:#fff
    classDef wait fill:#d32f2f,stroke:#333,stroke-width:2px,color:#fff
    class A master
    class B,E,G decision
    class C,D,H,I action
    class F wait
```
---

## Features

* Installs required dependencies (Java, curl)
* Creates a dedicated `jenkins` user and workspace
* Downloads the Swarm client JAR (from master or fallback repository)
* Configures Swarm agent startup script from template
* Sets up a systemd service for persistent agent execution
* Supports multiple agents defined in inventory
* Fully configurable through variables

---

## Repository Structure

```
jenkins-agent-ansible/
├── .gitignore
├── inventory/
│   └── hosts.yml.example        # Example inventory for agents
├── playbook.yml                 # Main Ansible playbook
├── roles/
│   ├── common/                  # Common setup tasks
│   │   └── tasks/main.yml
│   └── jenkins_agent/           # Jenkins agent configuration
│       ├── handlers/main.yml
│       ├── tasks/main.yml
│       └── templates/swarm-agent.sh.j2
└── vars/
    └── agents_config.yml.example # Example agent configuration variables
```

---

## Prerequisites

* Ansible 2.9+ installed on the control machine
* SSH access to agent servers with key authentication
* Jenkins master already running and accessible
* Valid Jenkins user credentials for agent connection

---

## Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/jenkins-agent-ansible.git
cd jenkins-agent-ansible
```

---

## Step 2: Configure Inventory

Copy the example inventory and edit it with your agent server details:

```bash
cp inventory/hosts.yml.example inventory/hosts.yml
```

Example (`inventory/hosts.yml`):

```yaml
all:
  children:
    jenkins_agents:
      hosts:
        agent1:
          ansible_host: "192.168.1.11"
          ansible_user: "ubuntu"
          ansible_ssh_private_key_file: "/path/to/key.pem"
        agent2:
          ansible_host: "192.168.1.12"
          ansible_user: "ubuntu"
          ansible_ssh_private_key_file: "/path/to/key.pem"
```

---

## Step 3: Configure Variables

Copy the example variables file:

```bash
cp vars/agents_config.yml.example vars/agents_config.yml
```

Edit `vars/agents_config.yml`:

```yaml
master_url: "http://192.168.1.10:8080"   # Jenkins master URL
agent_username: "agent_username"         # Jenkins user with agent permissions
agent_password: "agent_password"         # User password or API token
executors: 2                             # Number of executors per agent
```

---

## Step 4: Run the Playbook

Execute the playbook against the inventory:

```bash
ansible-playbook -i inventory/hosts.yml playbook.yml
```

This will:

1. Install dependencies
2. Create `jenkins` user and workspace
3. Download and configure the Swarm client
4. Create the startup script and systemd service
5. Start and enable the agent service

---

## Step 5: Verify the Setup

* Log into Jenkins master at `http://<master-ip>:8080`
* Navigate to **Manage Jenkins > Nodes and Clouds > Nodes**
* Confirm that the agents (e.g., `agent1`, `agent2`) are connected and ready

---

## Notes

* If the Swarm client cannot be downloaded from the master, the role falls back to the official Jenkins repository.
* All configuration values (master URL, credentials, executors) are defined in `vars/agents_config.yml`.
* For production use, secure credentials using **Ansible Vault** instead of plain text.

---

## Related Repositories

* [jenkins-master-ansible](https://github.com/Maede-alv/jenkins-master-ansible) – Automates Jenkins master setup
* [jenkins-jobdsl](https://github.com/Maede-alv/jenkins-jobdsl) – Job definitions as code
