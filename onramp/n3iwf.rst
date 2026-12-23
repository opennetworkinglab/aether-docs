Non-3GPP Interworking Function
------------------------------

Aether can be configured to work with the open source Non-3GPP Interworking
Function (n3IWF) to allow internet connectivity to non-3GPP devices through
the 5G core network.

The following assumes familiarity with the N3IWF stack, but it is
**not** necessary to separately install the N3IWF NF. OnRamp
installs both the Aether Core and N3IWF, plus the networking needed
to interconnect the two.

The blueprint includes the following:

* Global vars file ``vars/main-n3iwf.yml`` gives the overall blueprint
  specification.

* Inventory file ``hosts.ini`` uses label ``[n3iwf_nodes]`` to denote
  the server(s) that host the N3IWF. The n3iwf blueprint installs the
  N3IWF on one server, with the 5G Core running on a separate server.
  The label has no servers by default, so add yours.

* Inventory label ``[n3iwue_nodes]`` denotes the server that hosts the
  N3IWUE, a UE to test the deployment end-to-end. It is optional, and has
  to be a third server.

* New make targets, ``n3iwf-install`` and ``n3iwf-uninstall``, to
  be executed along with the standard SD-Core installation (see  below),
  and ``n3iwue-install``, ``n3iwue-test`` and ``n3iwue-uninstall`` for the UE.

* The ``deps/n3iwf`` directory defines the Ansible Roles and
  Playbooks required to deploy the N3IWF.

To use/deploy a N3IWF instance, first copy the vars file to ``main.yml``:

.. code-block::

   $ cd vars
   $ cp main-n3iwf.yml main.yml

You will see the main difference is the addition of the ``n3iwf``
section:

.. code-block::

   n3iwf:
     docker:
       image: ghcr.io/omec-project/5gc-n3iwf:rel-1.3.3
       network:
         name: host
     servers:
       0:
         conf_file: deps/n3iwf/roles/n3iwf/templates/n3iwf-default.yaml
         # Example addresses: replace them with addresses of the N3IWF node
         n3iwf_ip: "172.20.0.2"
         n2_ip: "172.21.0.2"
         n3_ip: "172.21.0.2"
         # Set only if N2 and N3 are separate networks: the Core's address on the N3
         # network, used as next hop towards the UPF. If unset, core.amf.ip is used.
         # upf_next_hop: "172.21.0.1"
         nwu_ip: "192.168.150.1/24"

The addresses are examples and **must be replaced** to match your deployment:

* ``n3iwf_ip`` is the address UEs connect to, using IKE and IPsec (UDP
  ports 500 and 4500).

* ``n2_ip`` and ``n3_ip`` are the addresses the N3IWF uses to reach the
  AMF (N2) and the UPF (N3), respectively.

* ``nwu_ip`` is the address of the N3IWF inside the IPsec tunnels, in CIDR
  form. UEs are assigned an inner address from the same subnet. The N3IWF
  creates this address, so choose a subnet that is not used elsewhere.

Addresses ``n3iwf_ip``, ``n2_ip``, and ``n3_ip`` must already be configured on
the server that hosts the N3IWF, and may be the same address. Also set
``core.amf.ip`` to the address of the server that hosts the Core.

If N2 and N3 are separate networks, two more settings are needed:

* ``upf_next_hop``, in the N3IWF's ``servers`` entry, is the address of the
  Core server on the N3 network. OnRamp installs a route to the UPF on the
  N3IWF server, with this address as the next hop. It defaults to
  ``core.amf.ip``, which would send uplink user traffic over the N2 network.

* ``core.networks.access.iface`` is the Core server's interface on the N3
  network. It defaults to the interface carrying the server's default route.
  See :ref:`UPF Networking <upf-networking>` for details.

Note that instead of downloading and compiling the latest N3IWF
software, this blueprint pulls in the published image corresponding
to variable ``docker.image``. If you plan to modify the N3IWF
software, you will need to change these values accordingly. See the
:doc:`Development Support </onramp/devel>` section for guidance.

The ``network`` block of the ``n3iwf`` section is meant to use the host's
network so the N3IWF can connect to the SD Core's user and control planes.

Note that the blueprint supports the deployment of multiple containerized
N3IWF instances and each instance is indicated as an index in the ``servers``
section. The number of entries must equal the number of servers in
``[n3iwf_nodes]``.

Variable ``conf_file`` is the path name of an N3IWF-specific configuration
file that includes parameters such as PLMN, TAC, slice, and the FQDN the
N3IWF identifies itself with.

The ``core`` section of ``vars/main.yml`` is similar to that used in
other blueprints, with two variable settings of note. First,
``networks.access.ran_subnet`` is the subnet that contains ``n3_ip``. Keep
the empty string (``""``) when the N3IWF is on the same L2 network as the
Core's access interface; otherwise, set it to that subnet, so the UPF can
route downlink traffic to the N3IWF.

Second, variable ``values_file`` is set to
``"deps/5gc/roles/core/templates/sdcore-5g-values.yaml"``, meaning UEs
use the same PLMN and IMSI range as gNBsim. When deploying with physical
UEs, edit the ``omec-sub-provision`` section of that file to match your SIM
cards, as described in the :doc:`Physical RAN </onramp/gnb>` blueprint. If
you change the PLMN, TAC, or slice, make the same change in the N3IWF's
``conf_file``.

To deploy the N3IWF blueprint, run the following:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make n3iwf-install

The last target waits until the N3IWF has connected to the AMF and is ready
to accept UEs. If that does not happen, it fails and prints the end of the
N3IWF's log. The usual causes are an address that is not configured on the
server, or an AMF that cannot be reached.

To verify that the AMF accepted the N3IWF, look for ``handle NG Setup
Response`` in the N3IWF's log:

.. code-block::

   $ docker logs n3iwf

To apply a change to the N3IWF's configuration, run ``make n3iwf-start``.

Test with N3IWUE
~~~~~~~~~~~~~~~~

The blueprint includes a UE, the open source
`N3IWUE <https://github.com/free5gc/n3iwue>`__ of free5GC, packaged as a
container. It sets up the IPsec tunnels to the N3IWF, registers with the Core,
and establishes a PDU session.

The UE runs on a server of its own. The following shows a deployment on three
servers, each network being a separate subnet:

.. list-table::
   :widths: 20 20 20 20
   :header-rows: 1

   * - Network
     - Core
     - N3IWF
     - UE
   * - N2
     - `10.150.0.10`
     - `10.150.0.11`
     -
   * - N3
     - `10.151.0.10`
     - `10.151.0.11`
     -
   * - N3IWF (UE access)
     -
     - `10.152.0.11`
     - `10.152.0.20`
   * - Management
     - `10.153.0.10`
     - `10.153.0.11`
     - `10.153.0.20`

The corresponding ``hosts.ini`` (credentials omitted) is:

.. code-block::

   [all]
   core ansible_host=10.153.0.10
   ran  ansible_host=10.153.0.11
   ue   ansible_host=10.153.0.20

   [master_nodes]
   core

   [worker_nodes]

   [n3iwf_nodes]
   ran

   [n3iwue_nodes]
   ue

And these are the settings to change in ``vars/main.yml``, where ``n3`` is the
name of the Core server's interface on the N3 network:

.. code-block::

   core:
     networks:
       access:
         iface: n3
         ran_subnet: "10.151.0.0/24"
     amf:
       ip: "10.150.0.10"

   n3iwf:
     servers:
       0:
         n3iwf_ip: "10.152.0.11"
         n2_ip: "10.150.0.11"
         n3_ip: "10.151.0.11"
         upf_next_hop: "10.151.0.10"

   n3iwue:
     servers:
       0:
         ue_ip: "10.152.0.20"
         imsi: "001010100007500"

``ue_ip`` is optional: if it is unset, the UE uses the source address of its
server's route to ``n3iwf_ip``. Either way, the address must already be
configured on the UE's server, and there must be no NAT between it and
``n3iwf_ip``. Everything else the UE needs is taken from the
``n3iwf`` section or, for the key, OPc, DNN and slice, from the template in
``n3iwue.servers[0].conf_file``, which matches the Core's default subscribers.

``imsi`` must be a subscriber of the Core, given as a quoted string of 15
digits. N3IWUE supports only a two-digit MNC: the IMSI is read as a
three-digit MCC, a two-digit MNC, and the MSIN. A PLMN with a three-digit MNC
therefore cannot be tested with N3IWUE; use another UE (see below).

With the N3IWF running, start the UE and test the user plane:

.. code-block::

   $ make n3iwue-install
   $ make n3iwue-test

The first target waits until the UE has a PDU session and prints its address;
if that does not happen, it fails and prints the end of the UE's log. The
second one pings the far side of the UPF from the UE.

The PDU session is in a VRF named ``vrf-pdu-1`` on the UE's server. To send
other traffic through the N3IWF, run it in that VRF:

.. code-block::

   $ docker exec n3iwue ip vrf exec vrf-pdu-1 ping -c 5 8.8.8.8

The UE does not notice when the N3IWF is restarted. Run ``make n3iwue-start``
afterwards to attach it again; the same target applies a changed configuration.

To deregister and remove the UE, run ``make n3iwue-uninstall``.

Connect Another UE
~~~~~~~~~~~~~~~~~~

Any other UE has to support non-3GPP interworking. Configure it with the
following:

* The address of the N3IWF (``n3iwf_ip``) and its FQDN, which is
  ``n3iwf.aether.org`` unless you change ``fqdn`` in ``conf_file``.

* An IMSI, key, and OPc from the ``subscribers`` block of
  ``sdcore-5g-values.yaml``. By default, that is an IMSI between
  ``001010100007500`` and ``001010100007599``.

* DNN ``internet``, and the slice with SST ``1`` and SD ``010203``.

* The N3IWF's certificate, if the UE authenticates the N3IWF. OnRamp
  generates a self-signed certificate for the FQDN, and stores it on the
  N3IWF server in ``/var/lib/n3iwf/tls/n3iwf.crt``.

The certificate is valid for 365 days. Running ``make n3iwf-start`` keeps
it while it is valid, and replaces it when it has expired or the FQDN has
changed. UEs must then be given the new one.

Uninstall
~~~~~~~~~

To remove the N3IWF, run the following:

.. code-block::

   $ make n3iwf-uninstall

This keeps the N3IWF's private key and certificate, so UEs still trust the
N3IWF if you install it again. To have new ones generated, remove directory
``/var/lib/n3iwf/tls`` from the server.
