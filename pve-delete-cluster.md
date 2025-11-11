# Removing a Proxmox Node from a Cluster

## Normal removal (node still in cluster with other members)

The proper way is to use `pvecm delnode <nodename>` from another cluster node. This cleanly removes the node from the cluster configuration.

Reference: https://pve.proxmox.com/wiki/Cluster_Manager#pvecm_delete_node

## Force removal (single node that accidentally created a cluster)

**Only use this if there are NO other nodes in the cluster.** If a node accidentally created a cluster and you want to reset it back to standalone:

```bash
systemctl stop pve-cluster corosync
pmxcfs -l
rm -R /etc/corosync/*
rm /etc/pve/corosync.conf
rm /var/lib/corosync/*
killall pmxcfs
systemctl start pve-cluster
```

This removes all cluster configuration and returns the node to standalone mode.

**Warning**: Never use this method if other nodes exist in the cluster - you'll break the cluster. Always use `pvecm delnode` from another node first.

Reference: https://pve.proxmox.com/wiki/Cluster_Manager#_remove_a_cluster_node
