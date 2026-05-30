# Hytale Server Provisioning

Hi there! This repo is designed to turn a raw, brand new ubuntu 2026.04 LTS server into a fairly simple and secure hytale server.

There are some things to be aware of- Due to the way they authenticate, it makes it kind of a pain ini the ass to get your system authenticated, so I need to work out the best way to do that.

## Prerequisites

This repository uses Python and Ansible. You can run this directly on the server you wish to convert, from a WSL instance, a jump box, etc- the important thing is that you have python3 >=3.12 and pip3 available.  
Once you copy/git-clone this repository, you can install ansible and the other prerequisites with this command:

``` bash
git clone https://github.com/morgajel/hytale-server hytale-server
cd hytale-server/
python3 -m venv .venv
source .venv/bin/activate
pip3 install --user -r requirements.txt
```

that should get you everything else you need.

## Quick Start


### Install Dependencies

First you'll need to install some Ansible collections used by this project.

```bash
ansible-galaxy install -r requirements.yml
```

### Create Inventory file

Next you'll need to specify where ansible should connect to set up and configure the hytale server. See `inventory.example.yml` for an example.

### Run Playbook

```bash
ansible-playbook -i inventory.yml playbook.yml
```

## Directory Structure

```
.
├── playbook.yml              # Main playbook
├── roles/
│   └── hytale/              # Role directory
│       ├── defaults/        # Default variables
│       ├── tasks/           # Task definitions
│       ├── handlers/        # Event handlers
│       ├── templates/       # Jinja2 templates
│       ├── meta/            # Role metadata
│       ├── vars/            # Override variables
│       └── tests/           # Test inventory
├── molecule/                # Molecule testing
│   └── default/
├── requirements.yml         # Ansible collections
├── requirements.txt         # python dependencies
└── .ansible-lint           # Linting configuration
```

## Role Variables

See `roles/hytale/README.md` for complete variable documentation.

Key variables for 16GB RAM system:
- `hytale_jvm_memory_min`: 6400m
- `hytale_jvm_memory_max`: 12800m

## Testing

```bash
molecule test
```

## Server Access

After successful deployment:

```bash
ssh testuser@192.168.0.13
sudo journalctl -u hytale-server -f
```

## Verification

Check service status:

```bash
ansible hytale_servers -i inventory.ini -m systemd_service -a "name=hytale-server"
```

