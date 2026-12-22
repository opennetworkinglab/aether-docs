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

* New make targets, ``n3iwf-install`` and ``n3iwf-uninstall``, to
  be executed along with the standard SD-Core installation (see  below).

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

Connect a UE
~~~~~~~~~~~~

You need a UE that supports non-3GPP interworking. Configure it with the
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
