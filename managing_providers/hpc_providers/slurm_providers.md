---
---

# Slurm Providers

Slurm is an open-source workload manager used to schedule jobs on HPC clusters. {{ site.data.product.title_short }} connects to the Slurm REST API (slurmrestd) to collect partitions, nodes, and active jobs.

## Requirements

- Slurm 25.11 or later, with `slurmrestd` running and reachable from the {{ site.data.product.title_short }} appliance (default port 6820).
- JWT authentication enabled: `AuthAltTypes=auth/jwt` and `AuthAltParameters=jwt_key=<path>` in `slurm.conf` and `slurmdbd.conf`.
- A JWT token for the account {{ site.data.product.title_short }} uses. Read-only access is enough for inventory.

## Generating a Token

On the Slurm controller, as root or SlurmUser:

    scontrol token username=<user> lifespan=<seconds>

Tokens expire. The default lifespan is 1800 seconds, so set a lifespan that suits your rotation policy. When the token expires, refresh fails until you update the token on the provider.

## Adding a Slurm Provider

1.  Browse to menu: **Compute > HPC > Providers**.
2.  Click **Configuration**, then click **Add a New HPC Provider**.
3.  Select **Slurm** from the **Type** list.
4.  Enter the **Name** of the provider. The **Name** is how the provider is labeled in the console.
5.  Select the appropriate **Zone** for the provider. By default, the zone is set to **default**.
6.  Under **Endpoints**, configure the following:
    - Select **Verify** or **Do not verify** for **SSL Verification**.
    - Enter the **Hostname or IP address** of the slurmrestd endpoint.
    - Enter the **API Port**. This defaults to 6820.
    - Enter the JWT token in the **Token** field.
    - Click **Validate** to confirm {{ site.data.product.title_short }} can connect to slurmrestd.
7.  Click **Add**.

## Collected Inventory

| Slurm | {{ site.data.product.title_short }} |
| ----- | ----- |
| Partitions | Queues |
| Nodes | Nodes |
| Pending and running jobs | Jobs |

Finished jobs stay visible only until Slurm removes them from the controller (`MinJobAge`, 300 seconds by default). Full job history stays in Slurm's accounting database. Queues, nodes, and jobs that no longer exist in Slurm are archived and purged after the configured retention period.