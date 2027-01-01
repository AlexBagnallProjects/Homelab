# Proxmox Virtualization with PBS Backups

Built a three-node Proxmox VE cluster for lab virtual machines. Backup storage for the cluster is a Proxmox Backup Server (PBS) datastore on hw1.

## Skills shown

- Proxmox VE cluster setup across three nodes
- Virtual machine placement and resource tracking
- Backup storage with Proxmox Backup Server
- Tracking CPU and memory use per node
- Identifying a single point of failure and writing it down

## Cluster

```mermaid
flowchart LR
  hw1["hw1<br/>Proxmox VE<br/>PBS datastore (pbs-backup)"]
  hw2["hw2<br/>Proxmox VE"]
  hw3["hw3<br/>Proxmox VE"]
  hw2 -->|backups| hw1
  hw3 -->|backups| hw1
  hw1 --- hw2
  hw2 --- hw3
```

## Resource snapshot

Numbers are from the build period. Recheck them before you rely on them.

| Node | CPUs | Memory in use |
|---|---|---|
| hw1 | 12 | 48% |
| hw2 | 16 | 32% |
| hw3 | 16 | 46% |

All three nodes have a lot of free disk space. Memory was the number to watch when placing VMs.

## Decisions

- **PBS on hw1.** Keeping the backup datastore on a node that also runs VMs is simple to set up. It also means hw1 is a single point of failure for backups.
- **Memory on VMs.** Memory ballooning is used on Proxmox guests. Domain controllers and search or database VMs should keep fixed memory, because their performance depends on it.

## Known gaps

- **Single backup target.** If hw1 fails, its backups are gone with it. The next step is an off-host copy of the PBS datastore.
- **Repository warning.** All three nodes show a "non-production-ready repository" warning, because the enterprise repository isn't configured. Choose a repository that matches the lab's licensing and update path.
- **Restore testing.** Backups are only proven once a restore has been tested. Add a restore test to a separate VM and write down the result.

## What this shows

- I can plan VM placement around memory, not just CPU.
- I can set up backups and also explain their weak points.
- I document the gaps I haven't closed yet.
