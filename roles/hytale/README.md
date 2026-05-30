# Hytale Server Ansible Role

Ansible role to provision and manage a secure Hytale game server on Ubuntu.

## Features

- Dedicated unprivileged service user account
- Systemd service unit with hardened security options
- Automatic firewall configuration (UFW)
- Configurable JVM heap allocation
- Daily universe data backups
- Idempotent design
- Comprehensive security sandboxing

## Requirements

- Ansible >= 2.10
- Ubuntu 26.04 (Resolute Raccoon)
- Java 25 JRE
- Internet connectivity for downloads

### Collections

```bash
ansible-galaxy install -r requirements.yml
```

## Role Variables

Variables defined in `defaults/main.yml`:

### Service User

- `hytale_user`: hytale
- `hytale_group`: hytale
- `hytale_user_shell`: /usr/sbin/nologin
- `hytale_user_home`: /var/lib/hytale

### Directories

- `hytale_install_dir`: /opt/hytale-server
- `hytale_installer_dir`: /opt/hytale-installer
- `hytale_data_dir`: /var/lib/hytale
- `hytale_config_dir`: /etc/hytale
- `hytale_log_dir`: /var/log/hytale

### Server Configuration

- `hytale_fqdn`: hytale.morgajel.net
- `hytale_port`: 5520 (UDP/QUIC)
- `hytale_bind_address`: 0.0.0.0
- `hytale_jvm_memory_min`: 6400m
- `hytale_jvm_memory_max`: 12800m

### Backups

- `hytale_backup_enabled`: true
- `hytale_backup_schedule`: "0 2 * * *" (02:00 daily)
- `hytale_backup_retention_days`: 7

## Usage

```yaml
- hosts: hytale_servers
  gather_facts: true
  become: true
  roles:
    - hytale
```

## Testing

Run molecule tests:

```bash
molecule test
```

Run idempotency check:

```bash
molecule idempotence
```

## Security

- ProtectSystem=full
- ProtectHome=yes
- NoNewPrivileges=yes
- PrivateTmp=yes
- Read-only root filesystem with specific RWX paths
- SystemCall filtering
- Kernel hardening options

### Download Configuration

- `hytale_downloader_url` - URL to Hytale downloader
- `hytale_downloader_checksum` - SHA256 checksum for integrity verification
- `hytale_downloader_timeout` (default: `300`) - Download timeout in seconds

### Service Configuration

- `hytale_restart_policy` (default: `on-failure`) - Systemd restart policy
- `hytale_restart_delay` (default: `10`) - Restart delay in seconds

## Dependencies

- `community.general` - Required for UFW firewall management

## Example Playbook

### Basic Installation

```yaml
---
- name: Deploy Hytale Server
  hosts: game_servers
  become: true
  roles:
    - hytale
```

### With Custom Configuration

```yaml
---
- name: Deploy Hytale Server with Custom Settings
  hosts: game_servers
  become: true
  vars:
    hytale_port: 5521
    hytale_jvm_memory_min: 2048m
    hytale_jvm_memory_max: 4096m
    hytale_bind_address: "{{ ansible_default_ipv4.address }}"
  roles:
    - hytale
```

## Security Considerations

### User Privilege Separation

The role creates a dedicated system user (`hytale` by default) to run the server process with minimal privileges. The service does **not** run as root.

### Systemd Security Hardening

The systemd service file includes security options:

- `NoNewPrivileges=true` - Prevents privilege escalation
- `PrivateTmp=true` - Private `/tmp` directory
- `ProtectSystem=strict` - Read-only root filesystem
- `ProtectHome=yes` - Hide home directories

### File Permissions

- Installation directory: `0750` (rwxr-x---)
- Game files: `u=rwX,g=rX,o=` (user read/write/execute, group read/execute)

### Checksum Verification

Downloads are verified using SHA256 checksums to prevent tampering. Update the `hytale_downloader_checksum` variable with the actual checksum value.

## Manual Login Requirement

The game download requires manual authentication with Hytale account. After running the playbook:

1. SSH into the target server
2. Log in as the hytale user or use `sudo -u hytale`
3. Navigate to the installer directory:
   ```bash
   cd /opt/hytale-installer
   ```
4. Run the downloader and complete authentication:
   ```bash
   ./hytale-downloader-linux-amd64 -download-path game.zip
   ```
5. After authentication completes, re-run the playbook to extract and start the server

## Starting the Server Manually

If needed, you can start the server manually after it's installed:

```bash
sudo systemctl start hytale-server
sudo systemctl enable hytale-server
```

## Connecting to the Server

1. Launch Hytale client
2. Go to Servers → Add Server
3. Enter: `<server_ip>:{{ hytale_port }}/auth`
4. In the server console, run: `/auth login device`

## Troubleshooting

### Check Service Status

```bash
sudo systemctl status hytale-server
sudo journalctl -u hytale-server -n 50 -f
```

### View Configuration

```bash
systemctl cat hytale-server
```

### Verify Permissions

```bash
ls -la /opt/hytale-server
ps aux | grep HytaleServer
```

## License

MIT-0

## Author

Your Name
