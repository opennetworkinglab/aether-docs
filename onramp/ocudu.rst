OCUDU
--------------------

Aether can be configured to work with the open source OCUDU gNB.
The blueprint supports the deployment of OCUDU in simulation mode,
using the OCUDU gNB together with the srsRAN UE simulator, and it
also supports hardware-backed deployments using either UHD-connected
USRPs or split 7.2 RU-based fronthaul.

The following assumes familiarity with the OCUDU stack, but it is
**not** necessary to separately install OCUDU. OnRamp installs both
the Aether Core and OCUDU, plus the networking needed to interconnect
the two.

The blueprint includes the following:

* Global vars file ``vars/main-ocudu.yml`` gives the overall blueprint
  specification.

* Inventory file ``hosts.ini`` uses label ``[ocudu_nodes]`` to denote
  the server(s) that host the gNB and (when configured in simulation
  mode) the UE. The OCUDU blueprint typically installs the gNB and UE
  on one server, with the 5G Core running on a separate server.

* New make targets, ``ocudu-gnb-install`` and ``ocudu-gnb-uninstall``,
  to be executed along with the standard SD-Core installation (see
  below). Operators that need a manual bring-up path can also use
  ``ocudu-gnb-start`` and ``ocudu-gnb-stop`` directly. When running a
  simulated UE, targets ``ocudu-uesim-start`` and
  ``ocudu-uesim-stop`` are also available. DPDK-enabled OCUDU nodes
  also expose ``ocudu-dpdk-install``, ``ocudu-dpdk-status``, and
  ``ocudu-dpdk-verify`` to prepare and validate RU-facing host state
  before starting the gNB.

* The ``deps/ocudu`` directory defines the Ansible Roles and
  Playbooks required to deploy the OCUDU gNB.

To use an OCUDU gNB, first copy the vars file to ``main.yml``:

.. code-block::

   $ cd vars
   $ cp main-ocudu.yml main.yml

You will see the main difference is the addition of the ``ocudu``
section:

.. code-block::

   ocudu:
     docker:
       container:
         gnb_image: aetherproject/ocudu:rel-1.2.1
         ue_image: aetherproject/srsran-ue:rel-1.2.1
       network:
         name: host
     simulation: true
     servers:
       0:
         gnb_ip: "10.76.28.115"
         gnb_conf: deps/ocudu/roles/gNB/templates/gnb_zmq.yaml
         ue_conf: deps/ocudu/roles/uEsimulator/templates/ue_zmq.conf
         dpdk:
           enabled: false
           hugepages: 2
           pf_iface: "enp81s0f3np3"
           du_mac_addr: "00:33:22:33:00:11"
           ru_mac_addr: "70:b3:d5:e1:5e:7e"
           vf_bdf: "0000:51:19.0"
           isolated_cpus: "3-15"
           # cpu_pinning:            # optional; derived from isolated_cpus when left out
           #   ofh_timing_cpu: 3
           #   ofh_txrx_cpu: "4"
           #   du_high_cpus: "5-15"

Variable ``simulation`` is set to ``true`` by default, causing OnRamp
to deploy the simulated UE. When set to ``false``, the simulated UE
is not deployed.

Note that instead of downloading and compiling the latest OCUDU
software, this blueprint pulls in the published images for both the
gNB and UE, corresponding to variables
``docker.container.gnb_image`` and ``docker.container.ue_image``,
respectively. If you plan to modify the OCUDU software, you will need
to change these values accordingly. See :ref:`RAN Development with
OCUDU <ocudu-development>` for how to build a custom OCUDU image from
modified source code using aether-docker-components and deploy it
with OnRamp.

The ``preflight`` block under ``ocudu.docker`` controls a Docker CPU
availability check that runs before the gNB starts. These settings are
available as optional overrides, with defaults inherited from the
OCUDU gNB role. Change them only when you need to disable the check or
point it at an image that is already mirrored into an airgapped
environment. By default, uninstalling the gNB also removes the probe
image unless another container still references it or airgapped mode is
enabled (without ``airgapped.allow_purge``); set
``purge_probe_image: false`` to keep it.

The ``network`` block of the ``ocudu`` section configures the gNB to
run using the host network.

The path names associated with variables ``gnb_conf`` and
``ue_conf`` are OCUDU-specific configuration files. As in the other
blueprints, give the full path relative to the OnRamp directory; a file
name alone is not found. The defaults shown above are for simulation
mode. The gNB template directory, ``deps/ocudu/roles/gNB/templates``,
also includes hardware-backed configurations for UHD-connected USRPs,
including ``gnb_uhd_b210.yaml`` and ``gnb_uhd_x310.yaml``. For RU-based
deployments, set ``gnb_conf`` to an RU-capable OCUDU configuration
file that matches your environment, such as
``gnb_dpdk_benetel.yaml`` for Benetel-based Open Fronthaul
deployments.

The ``dpdk`` block under each entry in ``ocudu.servers`` configures
host preparation for RU-facing DPDK deployments. In particular,
``enabled`` turns on the prerequisite playbook for that OCUDU node,
``hugepages`` reserves 1 GB hugepages, ``pf_iface`` identifies the
fronthaul PF used to create VF 0, ``ru_mac_addr`` identifies the RU
fronthaul port, ``du_mac_addr`` optionally overrides the VF MAC
rendered into the gNB config, ``vf_bdf`` optionally overrides the
auto-discovered VF PCI address, and ``isolated_cpus`` defines the CPUs
reserved for the DPDK gNB process. The ``vf_bdf`` value shown above is
specific to one host: replace it with the PCI address of your VF 0, or
set it to ``""`` to have OnRamp discover the address.

``isolated_cpus`` is a Linux CPU list, the same syntax as the kernel's
``isolcpus=``: single CPUs and ranges joined by commas, such as
``3-15`` or ``28-33,84-89`` (for example, the whole physical cores of
one socket). The gNB container is confined to these CPUs, and three
real-time thread roles are pinned inside them, in ascending CPU order:
the Open Fronthaul timing thread, which busy-waits on a CPU of its
own; the fronthaul TX/RX thread (DPDK lcore 1); and the DU-high worker
pool, which takes the remaining CPUs. OnRamp reads the host's
hyperthread siblings from sysfs and, where it can, keeps the siblings
of the two fronthaul threads out of the DU-high pool, so a busy worker
does not share a physical core with them. This separation is not
guaranteed: the siblings are used anyway when leaving them out would
empty the pool, a ``du_high_cpus`` override (see below) is used as
given, and nothing is separated on a host whose sysfs has no topology
information. Pinning needs at least three CPUs; with fewer and no
``cpu_pinning`` overrides, the install prints a warning and the
threads float over ``isolated_cpus``, which can cause late fronthaul
symbols.

The optional ``cpu_pinning`` block overrides any of the three roles:
``ofh_timing_cpu`` (a single CPU), ``ofh_txrx_cpu`` and
``du_high_cpus`` (CPU lists). Whatever it leaves out is derived from
the rest of ``isolated_cpus``. The install stops before rendering the
gNB config if an override lies outside ``isolated_cpus``, if two roles
share a CPU, if no CPU is left for a role the overrides leave out, or
if it has an unknown key.

Note: we can deploy multiple OCUDU gNBs simultaneously by adding as
many servers under ``ocudu.servers`` section.

The ``core`` section of ``vars/main.yml`` is similar to that used in
other blueprints, with two variable settings of note. First,
set ``networks.access.ran_subnet`` to the correct RAN subnet for your deployment.
As a general rule, ``core.networks.access.ran_subnet`` is set to the empty (``""``)
string whenever a physical gNB is on the same L2 network as the Core.

Second, variable ``values_file`` is set to
``"deps/5gc/roles/core/templates/sdcore-5g-values.yaml"`` by default,
meaning simulated UEs use the same PLMN and IMSI range as gNBsim.
When deploying with physical UEs, it is necessary to replace that
values file with one that matches the SIM cards you plan to use. One
option is to reuse the values file also used by the :doc:`Physical RAN
</onramp/gnb>` blueprint, meaning you would set the variable as:

.. code-block::

   values_file: "deps/5gc/roles/core/templates/sdcore-5g-values.yaml"

That file should be edited, as necessary, to match your configuration.

To deploy the OCUDU blueprint in simulation mode, run the following:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make ocudu-gnb-install
   $ make ocudu-uesim-start

When ``ocudu.simulation`` is set to ``true``, target
``ocudu-uesim-start`` starts the simulated srsRAN UE, installs its
rendered ``ue_conf`` file, configures a default route inside the UE
network namespace based on
``core.upf.instances.default.ue_ip_pool``, and then runs a ping test
toward the Core subnet derived from ``core.networks.core.subnet``. In other words, this step does more than
launch the UE; it also performs a basic end-to-end connectivity check.

To deploy the OCUDU blueprint with a USRP and physical UE, set
``ocudu.simulation`` to ``false``, update ``ocudu.servers[0].gnb_conf``
to the path of the appropriate hardware-backed template (for example,
``deps/ocudu/roles/gNB/templates/gnb_uhd_b210.yaml`` or
``deps/ocudu/roles/gNB/templates/gnb_uhd_x310.yaml``), and make sure the
PLMN-related values in ``core.values_file``, the selected
``gnb_conf`` file, and the SIM cards you plan to use are consistent.
Then run the following Make targets:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make ocudu-gnb-install

To deploy the OCUDU blueprint with radio units (RUs), also set
``ocudu.simulation`` to ``false`` and point ``ocudu.servers[0].gnb_conf``
to an RU-capable OCUDU configuration file that matches your RU,
fronthaul, and DPDK settings (for example,
``deps/ocudu/roles/gNB/templates/gnb_dpdk_benetel.yaml``). This is the
path used for split 7.2 Open Fronthaul deployments, including the
Benetel RU examples bundled with this branch. For DPDK-enabled nodes,
also enable the per-node ``dpdk`` block and set at least ``pf_iface``,
``ru_mac_addr``, and ``isolated_cpus`` to match your host. Once that
configuration is ready, prepare the host before starting the gNB:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make ocudu-dpdk-install
   $ make ocudu-gnb-install

.. note::

  ``make ocudu-dpdk-install`` may reboot the OCUDU host to activate
  the realtime kernel and CPU isolation settings. Plan for that
  interruption before running the command, and rerun the follow-up
  status or verify step after the host comes back.

The DPDK install step is intentionally separate because
``ocudu-gnb-install`` only reaches the gNB through ``ocudu-gnb-start``,
and that start path performs the same readiness-marker gate as
``ocudu-dpdk-status``. In other words, ``ocudu-gnb-install`` will
fail early when DPDK is enabled but not yet prepared; it does not
replace ``ocudu-dpdk-install`` and it does not run the stronger
runtime checks from ``ocudu-dpdk-verify``. For DPDK-enabled RU nodes,
``ocudu-gnb-install`` is therefore not a complete one-step bring-up.

Run ``ocudu-dpdk-status`` when you want to check readiness without
starting the gNB, and run ``ocudu-dpdk-verify`` when you want the
stronger runtime validation of services, hugepages, and VF binding.
The same DPDK preparation also installs a persistent
``vf-bootstrap.service`` so VF 0 is recreated and rebound to
``vfio-pci`` across host reboots before later verify or gNB start
steps.

In both hardware-backed cases, do not run ``ocudu-uesim-start``.
The UE simulator is only supported when ``ocudu.simulation`` is set
to ``true``; if you run ``ocudu-uesim-start`` with
``ocudu.simulation`` set to ``false``, the playbook aborts
immediately with a ``Simulation is not enabled`` error message.

.. _ocudu-host-process:

Running OCUDU as a Host Process on a Separate Machine
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The steps above have OnRamp run the gNB (and, optionally, the simulated UE)
as Docker containers. Some users instead build OCUDU from source and run
the ``gnb`` binary directly on a machine that OnRamp does not deploy
the gNB to, for example while developing or debugging the RAN. This
section covers only what is specific to connecting such a gNB to an
Aether Core that OnRamp deploys on a *different* machine. For
everything about OCUDU itself, follow the official OCUDU
documentation:

* `Installation <https://docs.ocudu.org/user_manual/installation/>`__:
  dependencies, build options, and optional realtime kernel.
* `Running OCUDU <https://docs.ocudu.org/user_manual/running/>`__:
  starting the gNB, privileges, and the ``ocudu_performance`` tuning
  script.
* `srsUE tutorial <https://docs.ocudu.org/tutorials/srsue/>`__:
  running the srsRAN UE against the gNB over ZeroMQ.
* `Configuration reference
  <https://docs.ocudu.org/user_manual/config_reference/>`__: every gNB
  configuration parameter.

The rest of this section uses the following example topology.
Substitute your own addresses throughout.

* **Core server** (``10.76.28.113``): runs OnRamp, Kubernetes, and
  SD-Core. This is the only machine listed under ``[master_nodes]``.

* **OCUDU machine** (``10.76.28.115``): runs the OCUDU ``gnb``
  process (and, in simulation mode, the srsRAN UE), connected to the
  radio (USRP or RU) if there is one.

Step 1: Deploy Kubernetes and SD-Core
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

On the Core server, start from the OCUDU blueprint's vars file
(``cp vars/main-ocudu.yml vars/main.yml``) and edit the ``core``
section:

* Set ``core.amf.ip`` to the Core server's IP address on the network
  that the OCUDU machine can reach (``10.76.28.113`` in this
  example). The gNB connects to the AMF at this address (SCTP port
  ``38412``). With the default N3 setup, it is also the next hop for
  the OCUDU machine's route to the UPF (see Step 2).

* If the OCUDU machine is on the same L2 network as the Core server's
  default-route interface (as in this example), leave
  ``core.networks.access.ran_subnet`` set to ``""``. OnRamp then
  derives the RAN subnet from that interface.

* If the OCUDU machine is on a different, routed subnet, the default N3
  setup does not work. That setup makes the Core server the gateway to
  the UPF's isolated access subnet. The OCUDU machine cannot use an
  off-link Core server as a next hop, so Linux rejects the route with
  ``Nexthop has invalid gateway``. Instead, apply the :doc:`Override
  Default N3 Subnet </onramp/n3subnet>` configuration. Set
  ``core.networks.access.gateway`` to the Core server's router, put the
  UPF's access address on the Core server's own subnet, and set
  ``ran_subnet`` to the OCUDU machine's subnet (e.g.,
  ``"10.76.29.0/24"``). Your routers then carry N3 traffic between the
  two subnets.

* Make sure the PLMN, TAC, and subscriber (IMSI/key) settings in
  ``core.values_file`` match the gNB configuration and the SIMs (or
  the simulated UE) you plan to use. The default values file uses PLMN
  ``00101`` and TAC ``1``, and its subscriber range includes the
  simulated UE's IMSI, ``001010100007500``.

Then install Kubernetes and SD-Core:

.. code-block::

   $ make k8s-install
   $ make 5gc-install

Do **not** run ``make ocudu-gnb-install``, ``make ocudu-gnb-start``, or
``make ocudu-uesim-start`` for the OCUDU machine. These targets start
the gNB and UE containers, which would compete with your host
processes for the N2 association, the ZMQ ports, or the radio.

Step 2: Connect the OCUDU Machine to the Core
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The gNB must reach the AMF (N2) at ``core.amf.ip`` and the UPF (N3).
With the default N3 setup, the UPF sits on the Core's access subnet,
``192.168.252.0/24`` by default (``core.networks.access.subnet``), with
address ``192.168.252.3``, and the Core server is the gateway to that
subnet. The OCUDU machine therefore needs:

* **A route to the UPF's access subnet via the Core server.** The
  default N3 setup always requires this route. The Core server must
  be directly reachable (same L2 network), because a route's next hop
  must be on-link. Skip the route if you applied the :doc:`Override
  Default N3 Subnet </onramp/n3subnet>` configuration in Step 1. The
  UPF's access address is then on the Core server's subnet, and your
  existing routers forward traffic between the gNB and the UPF.

* **ARP and reverse-path-filter settings** that OnRamp applies to its
  own OCUDU nodes: ``net.ipv4.conf.all.arp_filter=1``,
  ``arp_ignore=1``, ``arp_announce=2``, and ``rp_filter=2``. They
  prevent the machine from answering ARP or dropping return traffic on
  the wrong interface when it has more than one.

* **Firewall openings** for SCTP port ``38412`` toward the Core server
  and GTP-U (UDP port ``2152``) in both directions, and a kernel with
  SCTP support (``sudo modprobe sctp``; some minimal or cloud kernels
  need the ``linux-modules-extra-$(uname -r)`` package).

There are two ways to apply the route and sysctls.

**Option A: Let OnRamp do it.** If the Core server can reach the OCUDU
machine over SSH, add it to ``hosts.ini`` under ``[ocudu_nodes]``
(with exactly one matching entry under ``ocudu.servers``, whose
``gnb_ip`` is the OCUDU machine's address) and run only the
host-preparation target. It does not install Docker or start any
container:

.. code-block::

   $ make ocudu-router-install

For DPDK/Open Fronthaul, ``make ocudu-dpdk-install`` and ``make
ocudu-dpdk-verify`` can likewise prepare the OCUDU machine (realtime
kernel, CPU isolation, hugepages, VF bound to ``vfio-pci``, PTP)
without Docker; see the DPDK description earlier on this page. Revert
the router settings later with ``make ocudu-router-uninstall`` (not
``ocudu-gnb-uninstall``, which also tries to remove the gNB container
and image).

**Option B: Do it by hand.** On the OCUDU machine:

.. code-block::

   $ sudo tee /etc/sysctl.d/90-aether-ocudu.conf <<'EOS'
   net.ipv4.conf.all.arp_filter = 1
   net.ipv4.conf.all.arp_ignore = 1
   net.ipv4.conf.all.arp_announce = 2
   net.ipv4.conf.all.rp_filter = 2
   EOS
   $ sudo sysctl --system
   $ sudo ip route add 192.168.252.0/24 via 10.76.28.113

The ``ip route`` command (like the route ``ocudu-router-install``
adds) does not survive a reboot. To make it persistent, add it to the
machine's network configuration; with netplan, for example, add a
``routes`` entry under the interface facing the Core server:

.. code-block::

   routes:
     - to: 192.168.252.0/24
       via: 10.76.28.113

With the N3 subnet override, skip the ``ip route`` command and the
``routes`` entry. ``make ocudu-router-install`` skips the route
automatically in that case.

Either way, confirm connectivity before starting the gNB:
``ping 10.76.28.113`` (AMF) and ``ping 192.168.252.3`` (UPF). With the
N3 subnet override, ping the UPF's
``core.upf.instances.default.access.ip`` instead.

Step 3: Build, Configure, and Run the gNB
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Build and run OCUDU as described in the official documentation, with
these Aether-specific points:

* **Release.** Build the release that Aether's published OCUDU image
  uses (``OCUDU_REF`` in aether-docker-components, currently
  ``release_26_10``), so that OnRamp's gNB configuration templates
  match your binary. Enable the backend for your radio:
  ``-DENABLE_ZEROMQ=ON`` for simulation mode, ``-DENABLE_UHD=ON`` for a
  USRP, or ``-DENABLE_DPDK=ON`` for Open Fronthaul.

* **Configuration.** Use OnRamp's templates in
  ``deps/ocudu/roles/gNB/templates`` (``gnb_zmq.yaml``,
  ``gnb_uhd_b210.yaml``, ``gnb_uhd_x310.yaml``, or
  ``gnb_dpdk_benetel.yaml``) as the starting point, since they match
  the Core's PLMN, TAC, and slice. Replace the Jinja expressions with
  the values OnRamp would have rendered:

  .. list-table::
     :header-rows: 1

     * - Placeholder
       - Replace with
     * - ``{{ core.amf.ip }}``
       - The Core server's address, e.g. ``10.76.28.113``.
     * - ``{{ gnb_ip }}``
       - The OCUDU machine's address facing the Core server, e.g.
         ``10.76.28.115``. The gNB binds N2 to this address and, since
         the templates do not set ``cu_up.ngu.socket``, N3 (GTP-U) as
         well.
     * - ``{{ gnb_id }}``
       - A gNB ID unique among the gNBs on this Core (OnRamp uses
         ``1000`` for its first OCUDU node).

  For example:

  .. code-block::

     $ sed -e 's/{{ core.amf.ip }}/10.76.28.113/' \
           -e 's/{{ gnb_ip }}/10.76.28.115/' \
           -e 's/{{ gnb_id }}/1000/' \
           gnb_zmq.yaml > gnb_config.yaml

  The DPDK template also references the VF PCI address
  (``ru_ofh.cells[0].network_interface``), the RU and DU MAC addresses,
  and the CPU pinning under ``hal`` and ``expert_execution``; replace
  the whole ``{% if %}`` … ``{% endif %}`` block with the branch that
  applies to your host. No ``{{`` or ``{%`` may remain in the file.
  The ``pcap`` entries point to ``/var/log/ocudu``, so create that
  directory or change the paths.

* **Running.** Start the gNB with ``-c gnb_config.yaml`` as described
  in OCUDU's running guide. For DPDK, OnRamp runs the gNB with
  realtime FIFO priority 90 pinned to ``isolated_cpus``; the
  host-process equivalent is ``sudo taskset -c <isolated_cpus> chrt -f
  90 gnb -c gnb_config.yaml``.

A successful start prints
``N2: Connection to AMF on 10.76.28.113:38412 completed``. If it does
not, check the AMF pod's logs on the Core server (``kubectl -n
aether-5gc get pods`` and ``kubectl -n aether-5gc logs <amf-pod>``).

Step 4 (Simulation Mode): Run the UE
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ZMQ connects the gNB and UE over ``127.0.0.1``, so the srsRAN UE also
runs on the OCUDU machine. Follow OCUDU's srsUE tutorial (srsRAN 4G
23.11 or later; aether-docker-components builds ``release_23_11``),
with these Aether-specific artifacts:

* Use OnRamp's ``deps/ocudu/roles/uEsimulator/templates/ue_zmq.conf``
  as the UE configuration. Its IMSI and keys match the default
  ``core.values_file``, its radio settings match ``gnb_zmq.yaml``, and
  it uses network namespace ``ue1`` (create it with ``sudo ip netns
  add ue1``). Its ``log`` and ``pcap`` entries also point to
  ``/var/log/ocudu``.

* After the UE attaches, route its traffic through the tunnel using
  the first address of ``core.upf.instances.default.ue_ip_pool``, and
  test connectivity to the Core server's gateway on the UPF's core
  (N6) network, ``192.168.250.1`` by default:

  .. code-block::

     $ sudo ip netns exec ue1 ip route replace default via 192.168.100.1 dev tun_srsue
     $ sudo ip netns exec ue1 ping -c 5 192.168.250.1

  Adjust both addresses if you changed ``ue_ip_pool`` or
  ``core.networks.core.subnet``.
