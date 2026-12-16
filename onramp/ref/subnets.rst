Network Subnets
---------------

OnRamp configures a set of subnets in support of a given Aether
deployment. The following subnets are defined in ``vars/main.yml``.
With the exception of ``core.networks.access.ran_subnet``, these variables typically
do not need to be modified for an initial deployment of a blueprint.

.. list-table::
   :widths: 20 25 50
   :header-rows: 1

   * - IP Subnet
     - Ansible Variable
     - Description
   * - `172.20.0.0/16`
     - ``core.networks.access.ran_subnet``
     - Assigned to container-based gNBs connecting to the Core via an
       overlay subnet. Other gNB implementations connect to the Core
       over the subnet assigned to the server's physical interface
       (the interface carrying the default route, unless overridden by
       ``core.networks.access.iface``). Takes a list of subnets
       when gNBs sit on more than one routed network; an entry may
       name its own gateway when its network sits behind another
       router.
   * - `192.168.250.0/24`
     - ``core.networks.core.subnet``
     - Subnet of the `core` network that connects UPF(s) to the
       Internet. By default the server is the gateway, at the first
       address (`192.168.250.1`).
   * - `192.168.252.0/24`
     - ``core.networks.access.subnet``
     - Subnet of the `access` network that connects UPF(s) to the RAN.
       By default the server is the gateway, at the first address
       (`192.168.252.1`).
   * - `192.168.100.0/24`
     - ``core.upf.instances.default.ue_ip_pool``
     - Assigned (by the Core) to UEs connecting to Aether. When
       multiple UPFs are deployed—in addition to the ``default``
       instance—each is assigned its own ``ue_ip_pool`` subnet.
   * - `192.168.150.0/24`
     - ``n3iwf.servers[0].nwu_ip``
     - Assigned (by the N3IWF) to UEs as their inner address in the
       IPsec tunnels. The variable holds the address of the N3IWF in
       this subnet (`192.168.150.1/24`). Used only by the N3IWF
       blueprint.
   * - `192.168.200.0/24`
     - ``core.ims.ue_ip_pool_ims``
     - IMS blueprint only. Assigned (by the Core) to UEs on the ``ims``
       DNN, served by the ``default`` UPF; must not overlap any
       ``ue_ip_pool``.
   * - `10.76.28.0/24`
     - N/A
     - Used throughout OnRamp documentation as an exemplar for the
       local subnet on which Aether severs and radios are deployed.
       Corresponds to the server's network interface (the one carrying
       the default route).
