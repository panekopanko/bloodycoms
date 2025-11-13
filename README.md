# BloodyComs

**BloodyAD Command Reference** - A blood-red interactive reference tool for BloodyAD commands.

Inspired by [WADComs](https://wadcoms.github.io/), BloodyComs provides an easy-to-use interface for finding the right BloodyAD commands for Active Directory privilege escalation during pentests and red team engagements.

## Features

### 🩸 Comprehensive BloodyAD Coverage
- **35+ commands** across all BloodyAD functions
- **Add, Get, Set, Remove** operations
- DCSync, RBCD, Shadow Credentials, and more

### ⚙️ Quick Variables Panel
- Input your environment variables once (domain, DC, credentials, etc.)
- Variables auto-populate in all commands
- Saved to browser localStorage for persistence
- Visual highlighting of variable placeholders

### 🔍 Smart Filtering
- **Action**: Filter by Add, Get, Set, Remove
- **Credentials**: Filter by Password or Hash
- **Category**: Privilege Escalation, Reconnaissance, Persistence

### 🩸 Beautiful UI
- Blood-red & purple gradient theme
- One-click command copying
- Real-time search across all commands
- Collapsible variables section
- Responsive design

### ⌨️ Keyboard Shortcuts
- Type any key to focus search
- `Esc` to clear all filters and search

## Usage

### Start the Web Server

```bash
cd bloodycoms
python3 -m http.server 8888
```

Then open your browser to: `http://localhost:8888`

### Using Variables

1. Click "⚙️ Quick Variables" to expand the variables panel
2. Fill in your environment details:
   - Domain (e.g., `corp.local`)
   - DC Host (e.g., `dc.corp.local`)
   - DC IP (e.g., `10.10.10.10`)
   - Username (e.g., `john`)
   - Password or NT Hash (e.g., `:aad3b435b51404ee...`)
   - Target, Group, Computer names
3. Variables automatically save on change
4. All commands will show with your variables substituted
5. Copy button includes your actual values

### Example Workflow

1. **Set Variables**: Fill in your domain info in the variables panel
2. **Filter by Action**: Click "Add" for privilege escalation commands
3. **Filter by Category**: Select "Privilege Escalation"
4. **Search**: Type "DCSync" to find relevant commands
5. **Copy**: Click the copy button to get the command with your variables

## Command Categories

### Add Commands (Privilege Escalation & Persistence)
- **DCSync Rights**: Grant replication privileges for credential dumping
- **Group Membership**: Add users to privileged groups (Domain Admins, etc.)
- **GenericAll**: Grant full control over objects
- **RBCD**: Resource-Based Constrained Delegation for impersonation
- **Shadow Credentials**: Add Key Credentials for passwordless auth
- **User/Computer**: Create new domain accounts
- **DNS Records**: Add DNS entries for spoofing
- **UAC Flags**: Modify User Account Control (ASREPRoast, etc.)

### Get Commands (Reconnaissance)
- **Object Attributes**: Retrieve LDAP properties
- **Writable Objects**: Find objects you can modify
- **Group Membership**: List user's group memberships
- **Children Objects**: List container contents
- **DNS Dump**: Enumerate all DNS records
- **Domain Trusts**: Display trust relationships
- **LDAP Search**: Custom queries with filters

### Set Commands (Modification)
- **Password**: Change user/computer passwords
- **Owner**: Take ownership of objects
- **Object Attributes**: Modify LDAP properties

### Remove Commands (Cleanup & Revocation)
- **DCSync Rights**: Revoke replication privileges
- **Group Membership**: Remove users from groups
- **GenericAll**: Revoke full control
- **RBCD/Shadow Credentials**: Remove delegation/key credentials
- **Objects**: Delete AD objects
- **DNS Records**: Remove DNS entries

## Variables Supported

| Variable | Description | Example |
|----------|-------------|---------|
| `DOMAIN` | Active Directory domain | `corp.local` |
| `HOST` | Domain Controller hostname | `dc.corp.local` |
| `DC_IP` | Domain Controller IP | `10.10.10.10` |
| `USER` | Username for authentication | `john` |
| `PASSWORD` | User password | `Password123!` |
| `HASH` | NTLM hash (with colon prefix) | `:aad3b435b51404ee...` |
| `TARGET` | Target user/object | `victim` |
| `GROUP` | Group name | `Domain Admins` |
| `COMPUTER` | Computer account name | `FAKE01$` |
| `NEWPASS` | New password to set | `NewPass123!` |

## Common Attack Paths

### DCSync Attack
1. Filter by "Add" + "Privilege Escalation"
2. Search "DCSync"
3. Use "Add DCSync Rights" command
4. Follow with secretsdump.py or mimikatz

### Group Membership Escalation
1. Search "groupMember"
2. Use "Add User to Group" with Domain Admins
3. Re-authenticate with new privileges

### RBCD Impersonation
1. Search "rbcd"
2. Use "Add RBCD Delegation"
3. Use Rubeus or impacket for impersonation

### Shadow Credentials
1. Search "shadowCredentials"
2. Use "Add Shadow Credentials"
3. Authenticate with generated certificate

## About

BloodyComs was created to make BloodyAD commands more accessible during Active Directory assessments. BloodyAD is a powerful Python-based tool for AD privilege escalation and manipulation from Linux.

## Credits

- **BloodyAD**: [CravateRouge/bloodyAD](https://github.com/CravateRouge/bloodyAD) - AD Privesc Swiss Army Knife
- **Inspiration**: [WADComs](https://wadcoms.github.io/) - Windows/AD offensive command reference
- **Theme**: Custom blood-red & purple gradient design

## Authentication Notes

BloodyAD supports multiple authentication methods:
- **Password**: `-p password`
- **NTLM Hash**: `-p :ntlmhash` (note the colon prefix)
- **Kerberos**: `-k` with optional TGT/keytab
- **Certificate**: `-c path/to/key:path/to/cert`
- **LDAPS**: Add `-s` flag for TLS encryption
- **Global Catalog**: Add `--gc` for forest-wide queries

## Tips

- Variables are stored in browser localStorage - they persist across sessions
- Use the "Clear All" button to reset all variables
- For hash authentication, include the colon prefix: `:ntlmhash`
- Filter combinations work together (e.g., "Add + Password + Privilege Escalation")
- Search works on command names, syntax, and descriptions
- Commands show highlighted variable placeholders when no variables are set
- Commands show actual values when variables are saved

## Security Notes

BloodyAD is designed for authorized security testing only. Always ensure you have explicit permission before using these commands in any environment. Misuse of these tools can result in legal consequences.
