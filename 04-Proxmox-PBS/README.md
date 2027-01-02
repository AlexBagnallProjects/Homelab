# Proxmox Virtualization with PBS Backups

Built a three-node Proxmox VE cluster for lab virtual machines. Backups go to a Proxmox Backup Server (PBS) on a separate mini PC (hw4), so the backup storage isn't on the same hardware as the VMs.

## Skills shown

- Proxmox VE cluster setup across three nodes
- Virtual machine placement and resource tracking
- Backup storage with Proxmox Backup Server on separate hardware
- Tracking CPU and memory use per node
- Identifying single points of failure and writing them down

## Layout

```mermaid
flowchart LR
  subgraph Cluster[Proxmox VE cluster]
    hw1["hw1<br/>Proxmox VE"]
    hw2["hw2<br/>Proxmox VE"]
    hw3["hw3<br/>Proxmox VE"]
    hw1 --- hw2
    hw2 --- hw3
  end
  hw4["hw4<br/>Proxmox Backup Server"]
  hw1 -->|backups| hw4
  hw2 -->|backups| hw4
  hw3 -->|backups| hw4
```

## Resource snapshot

Numbers are from the build period for the three cluster nodes. Recheck them before you rely on them.

| Node | Role | CPUs | Memory in use |
|---|---|---|---|
| hw1 | Cluster node | 12 | 48% |
| hw2 | Cluster node | 16 | 32% |
| hw3 | Cluster node | 16 | 46% |
| hw4 | PBS backup server | n/a | n/a |

All three cluster nodes have a lot of free disk space. Memory was the number to watch when placing VMs.

## Decisions

- **PBS on its own mini PC (hw4).** If a cluster node or the whole cluster fails, the backups survive on separate hardware. Keeping backup storage on a VM host would put the backups at risk from the same failure.
- **Memory on VMs.** Memory ballooning is used on Proxmox guests. Domain controllers and search or database VMs should keep fixed memory, because their performance depends on it.

## Known gaps

- **Single backup target.** hw4 is now the only copy of the backups. If it fails, the VMs keep running, but backups stop until it's restored. The next step is an off-site or second copy of the PBS datastore.
- **Repository warning.** All three cluster nodes show a "non-production-ready repository" warning, because the enterprise repository isn't configured. Choose a repository that matches the lab's licensing and update path.
- **Restore testing.** Backups are only proven once a restore has been tested. Add a restore test to a separate VM and write down the result.

## What this shows

- I can plan VM placement around memory, not just CPU.
- I separate backup storage from the systems it protects.
- I document the gaps I haven't closed yet.
