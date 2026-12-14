# HPC Providers

In {{ site.data.product.title_short }}, an HPC provider is a workload manager (scheduler)
that runs jobs on a high-performance computing cluster. {{ site.data.product.title_short }}
connects to the scheduler's API to collect its queues, nodes, and active jobs.

The web interface uses thumbnails to represent HPC providers. Each thumbnail
contains four quadrants, which display basic information about each provider:

1.  Number of nodes

2.  Number of queues

3.  Scheduler type

4.  Authentication status

For information on managing specific HPC providers, see the following.

* [Slurm Providers](./hpc_providers/slurm_providers.html)