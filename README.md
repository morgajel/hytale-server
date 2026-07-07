# Hytale Server Provisioning

Hi there! The goal of this repo is to turn a raw, brand new ubuntu 2026.04 LTS server into a fairly simple and secure hytale server with minimal configuration. All you need to do is clone this repository, create an inventory.yml file (based on the inventory.example.yml file), and run it.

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
ansible-galaxy install -r requirements.yml

```

that should get you everything else you need.

## Quick Start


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
├── requirements.yml         # Ansible collections
├── requirements.txt         # python dependencies
└── .ansible-lint           # Linting configuration
```
