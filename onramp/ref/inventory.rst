Host Inventory
--------------

Each blueprint is deployed to the set of servers identified in an
Ansible inventory file (``hosts.ini``). The following identifies the
`host groups` that OnRamp currently supports.

In the default single-node inventory, the controller host is labeled
``node1`` even when it resolves to ``127.0.0.1`` for local execution.
The GitHub Actions workflows in the ``aether-onramp`` repository under
``.github/workflows`` do not use that exact aliasing scheme: the
single-node workflows generate ``hosts.ini`` through shared helper
scripts, using ``localhost`` and ``ansible_connection=local``.

.. list-table::
   :widths: 25 50
   :header-rows: 1

   * - Host Group
     - Description
   * - `[master_nodes]`
     - Servers hosting Kubernetes Controller.
   * - `[worker_nodes]`
     - Worker servers in Kubernetes Cluster.
   * - `[gnbsim_nodes]`
     - Servers hosting gNBsim containers.
   * - `[ueransim_nodes]`
     - Servers hosting UERANSIM process.
   * - `[oai_nodes]`
     - Servers hosting OAI gNB (and optionally UE) containers.
   * - `[srsran_nodes]`
     - Servers hosting srsRAN gNB (and optionally UE) containers.
   * - `[ocudu_nodes]`
     - Servers hosting OCUDU gNB (and optionally UE) containers.
   * - `[n3iwf_nodes]`
     - Servers hosting N3IWF containers.
   * - `[n3iwue_nodes]`
     - Servers hosting N3IWUE containers, the UE of the N3IWF blueprint.

The `[worker_nodes]` group can be empty, but must be present.  The
other groups are blueprint-specific, and with the exception of
`[ueransim_nodes]` and `[n3iwue_nodes]`, may be the same as the `[master_nodes]`, making it
possible for the blueprint to require only a single server.
