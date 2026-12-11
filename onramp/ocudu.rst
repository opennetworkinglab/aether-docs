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
         gnb_image: aetherproject/ocudu:rel-1.1.0
         ue_image: aetherproject/srsran-ue:rel-1.1.0
       network:
         name: host
     simulation: true
     servers:
       0:
         gnb_ip: "10.76.28.115"
         gnb_conf: gnb_zmq.yaml
         ue_conf: ue_zmq.conf
         dpdk:
           enabled: false
           hugepages: 2
           pf_iface: "enp81s0f3np3"
           du_mac_addr: "00:33:22:33:00:11"
           ru_mac_addr: "70:b3:d5:e1:5e:7e"
           vf_bdf: ""
           isolated_cpus: "3-23"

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
``ue_conf`` are OCUDU-specific configuration files. The defaults shown
above are for simulation mode. The template directory also includes
hardware-backed gNB configurations for UHD-connected USRPs, including
``gnb_uhd_b210.yaml`` and ``gnb_uhd_x310.yaml``. For RU-based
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
auto-discovered VF PCI address, and ``isolated_cpus`` defines the CPU
range reserved for the DPDK gNB process.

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
to point to the appropriate hardware-backed template (for example,
``gnb_uhd_b210.yaml`` or ``gnb_uhd_x310.yaml``), and make sure the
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
fronthaul, and DPDK settings. This is the path used for split 7.2
Open Fronthaul deployments, including the Benetel RU examples bundled
with this branch. For DPDK-enabled nodes, also enable the per-node
``dpdk`` block and set at least ``pf_iface``, ``ru_mac_addr``, and
``isolated_cpus`` to match your host. Once that configuration is
ready, prepare the host before starting the gNB:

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
