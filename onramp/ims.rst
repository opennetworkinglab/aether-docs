IMS (VoNR)
--------------------

Aether can be configured to serve an IP Multimedia Subsystem (IMS), so
that UEs can place Voice over New Radio (VoNR) calls through the 5G
Core. OnRamp configures the Core for the IMS and deploys the IMS
itself in the same Kubernetes cluster, in namespace ``ims``, using the
``ims`` Helm chart published at ``oci://ghcr.io/opennetworkinglab/ims``
(built from the `ims-helm-charts
<https://github.com/opennetworkinglab/ims-helm-charts>`__ repo). The
IMS includes the CSCFs, RTPengine, an IMS DNS, and PyHSS (the IMS HSS,
backed by MySQL).

The blueprint includes the following:

* Global vars file ``vars/main-ims.yml`` gives the overall blueprint
  specification.

* Inventory file ``hosts.ini`` needs no new host group: the IMS runs
  in the Kubernetes cluster of the Core (``[master_nodes]`` and
  ``[worker_nodes]``).

* New make targets, ``aether-ims-install`` and
  ``aether-ims-uninstall`` (aliases of ``ims-install`` and
  ``ims-uninstall``), to be executed after the standard SD-Core
  installation (see below).

* The ``deps/ims`` directory defines the Ansible Roles and Playbooks
  required to deploy the IMS.

The Core side of the blueprint uses the standard values file,
``deps/5gc/roles/core/templates/sdcore-5g-values.yaml``, which renders
the IMS configuration whenever ``core.ims`` is defined. (Earlier
releases used a separate ``sdcore-5g-values-ims.yaml`` file, which has
been removed; set ``core.values_file`` back to the standard file if
your ``vars/main.yml`` still references it.) With ``core.ims`` set:

* The SMF gives ``core.ims.pcscf_ip`` to the UEs as their P-CSCF
  address.

* When ``core.ims.ue_ip_pool_ims`` is also set, simapp adds an ``ims``
  DNN (5QI 5, IMS signaling in TS 23.501 Table 5.7.4-1) to the
  subscriber IP domains, and the built-in UPF serves that DNN from the
  given pool. Unlike the other UE pools, the IMS pool is routed but
  not masqueraded, since the P-CSCF and RTPengine must see the UEs'
  own addresses. The node they run on therefore needs a route back to
  the pool; otherwise their replies cannot reach the UEs. When the
  ``core`` network of the built-in UPF uses the server as its gateway
  (``gateway: host``, the default), the Core router role routes the
  pool to that UPF on the master node only. If ``ims.host_node`` pins
  the P-CSCF and RTPengine to a worker node, route the IMS pool via
  the master node's address on that worker (e.g., ``sudo ip route
  replace 192.168.200.0/24 via <master-ip>``, made persistent with
  the worker's network configuration), or on the router through which
  the worker reaches the master. With an external ``gateway``, OnRamp
  configures nothing on the host for that network, so you must route
  the IMS pool to the built-in UPF's ``core`` address yourself, on the
  router through which the node running the P-CSCF and RTPengine
  reaches the UEs. See :doc:`Network Details </onramp/network>` for
  these gateway settings and for the constraints the IMS pool places
  on the other UPF pools.

* The Application Function (AF) of the 5G control plane is deployed.
  The P-CSCF calls it at
  ``http://af.aether-5gc.svc.cluster.local:7782/api/nf``, and the AF
  turns those requests into ``Npcf_PolicyAuthorization`` requests to
  the PCF, which sets up the QoS flows of the calls.

.. note::

   The only IMS supported is the one this blueprint deploys, in the
   same cluster as the Core. The AF is reached only through its
   in-cluster Service (OnRamp gives it no external address), and its
   ``/api/nf`` interface is specific to the Aether P-CSCF rather than
   a 3GPP interface. A third-party IMS, or the ``ims`` chart deployed
   outside this cluster or without this blueprint, has not been tested
   and is not supported.

   The blueprint has been tested on a single-node cluster, with VoNR
   calls between two pairs of phones. Running the P-CSCF and
   RTPengine on a worker node (``ims.host_node``, with the route to
   the IMS pool described above) has not been tested.

To deploy the IMS, first copy the vars file to ``main.yml``:

.. code-block::

   $ cd vars
   $ cp main-ims.yml main.yml
   $ cd ..

The main differences from other blueprints are the ``core.ims`` block
and the new ``ims`` section:

.. code-block::

   core:
     values_file: "deps/5gc/roles/core/templates/sdcore-5g-values.yaml"
     ...
     ims:
       pcscf_ip: "10.76.28.113"   # address of the node that runs the P-CSCF and RTPengine
       ue_ip_pool_ims: "192.168.200.0/24"

   ims:
     provisioning:
       enabled: true
     helm:
       local_charts: false
       chart_ref: oci://ghcr.io/opennetworkinglab/ims
       chart_version: 0.0.6

Edit these settings as follows:

* ``core.ims.pcscf_ip`` is the address of the node that runs the
  P-CSCF and RTPengine. Both use the node's network, so that UEs reach
  them through the UPF. On a multi-node cluster, set ``ims.host_node``
  to that node's ``kubernetes.io/hostname`` to pin them there; a
  worker node also needs a route to the IMS pool via the master node
  (see above).

* ``core.ims.ue_ip_pool_ims`` is the UE address pool of the ``ims``
  DNN.

* The AF is deployed by default. To deploy the Core without it, set
  ``deploy: false`` under ``config.af`` of the ``5g-control-plane``
  section of the Core values file (a commented-out ``af`` block marks
  the place):

  .. code-block::

     5g-control-plane:
       config:
         af:
           deploy: false

  Note that ``aether-ims-install`` needs the AF and fails without it,
  so disable it only for a Core that serves no IMS.

* ``ims.helm.chart_version`` selects the version of the published
  ``ims`` chart. To use a local copy of the chart instead (e.g., for
  development or an airgapped site), set ``ims.helm.local_charts:
  true`` and ``ims.helm.chart_ref`` to its path on the host that runs
  Ansible; the directory holding it is copied to the master node.

Other settings, with their defaults, are documented in
``deps/ims/vars/main.yml``:

* ``ims.mcc`` / ``ims.mnc``: The PLMN of the IMS domain
  (``ims.mnc<MNC>.mcc<MCC>.3gppnetwork.org``, with a 2-digit MNC
  padded to 3 digits by a leading 0, per TS 23.003 clause 13.2). UEs
  derive their IMS domain from their IMSI, so this must be a PLMN of
  the Core. Left empty (the default), it is taken from the network
  slices of the Core's simapp configuration; set both, as quoted
  strings, only when the Core has more than one PLMN. Either way, the
  install checks the PLMN against those network slices, so a PLMN
  configured only through the SD-Core webui must also be in the
  ``network-slices`` block of the Core values file.

* ``ims.dns.cluster_ip``: The fixed ClusterIP of the IMS DNS Service,
  which every IMS pod uses as its resolver. Left empty (the default),
  the address used by a previous install is kept, or else Kubernetes
  allocates one from the cluster's Service network.

* ``ims.provisioning``: With ``enabled: true`` (as in
  ``main-ims.yml``), the install provisions PyHSS with the Core's
  subscribers. By default (``from_simapp: true``) these are read from
  the simapp configuration the Core was installed with
  (``/tmp/sdcore-5g-values.yaml`` on the master node): the IMSI ranges
  and keys of ``omec-sub-provision``, and the MSISDNs of the device
  group holding them. A UE is thus defined once, for both the Core and
  the IMS. Only IMSIs in a device group that a network slice serves
  (``site-device-group``) are provisioned, and every such IMSI needs an
  MSISDN, since the IMS also identifies a subscriber by its ``tel`` URI
  (TS 23.003 clause 13.4): either a ``msisdns`` list paired by position
  with ``imsis``, or ``msisdn-start`` alongside ``imsi-start`` and
  ``imsi-end``. The install fails if one is missing. The default Core
  values file gives every IMSI an MSISDN; keep doing so when you add
  your own (see :doc:`Physical RAN </onramp/gnb>`).
  Alternatively, set ``from_simapp: false`` and list the
  ranges in ``ims.provisioning.subscribers``. Note that a changed key
  is not updated in an existing subscriber. The IMS reads only the
  values file, never the SD-Core webui: subscribers, Device Groups
  (and their MSISDNs) or Slices added or changed through the webui
  after the Core install are not seen. Make such changes in the Core
  values file instead, or list the IMS subscribers explicitly with
  ``from_simapp: false``.

* ``ims.security_context``: The ``securityContext`` of every IMS
  container (chart 0.0.5 or later). Where the node's AppArmor keeps a
  container from signaling its own processes (seen on Ubuntu 26.04
  with containerd 2.3), MySQL crash loops with ``pkill: killing pid
  ... failed: Permission denied`` and ``A mysqld process already
  exists``, and PyHSS, the CSCFs and the SMSC fail with it. Left empty
  (the default), the install runs the IMS containers unconfined by
  AppArmor when a node that can run them (``ims.host_node``, or else
  any node of the cluster) is Ubuntu 26.04 or later, which is the
  same as setting:

  .. code-block::

     ims:
       security_context:
         appArmorProfile:
           type: Unconfined

  On other nodes, the containers are left as they are. Set it to
  ``{}`` to keep the node's AppArmor profile everywhere; any other
  value is used as given. To set it for a single component instead,
  use ``ims.values.<component>.securityContext``.

* ``ims.values``: Any other value of the ``ims`` chart (image tags,
  resources, and so on), merged over the ones the blueprint sets.

To deploy the IMS blueprint, run the following from the main OnRamp
directory:

.. code-block::

   $ make aether-k8s-install
   $ make aether-5gc-install
   $ make aether-ims-install

The Core must be installed first: ``aether-ims-install`` checks that
the ``af`` Service exists in namespace ``aether-5gc``, and reads the
Core's values file to derive the IMS PLMN and subscribers. The install
creates namespace ``ims`` (labeled to allow privileged pods, since
RTPengine runs privileged), installs the chart, and waits for it to be
ready, which can take several minutes on first start while MySQL
initializes. When provisioning is enabled, the result is reported by
the ``pyhss-provision`` Job:

.. code-block::

   $ kubectl -n ims logs job/pyhss-provision

The P-CSCF listens for SIP on ``core.ims.pcscf_ip``, port 5060.

``make aether-ims-uninstall`` removes the Helm release and the ``ims``
namespace, and with it the MySQL volume where PyHSS keeps its
subscribers.
