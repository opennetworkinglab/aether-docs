Other Blueprints
-----------------------

The previous sections describe how to deploy three Aether blueprints,
corresponding to three variants of ``var/main.yml``. This section
documents additional blueprints, each defined by a combination of
Ansible components:

* A ``vars/main-<blueprint>.yml`` file, checked into the
  ``aether-onramp`` repo, is the "root" of the blueprint
  specification.

* A ``hosts.ini`` file, documented by example, specifies the target
  servers required by the blueprint.

* A set of Make targets, defined in a component directory under
  ``deps`` and imported into OnRamp's global Makefile, provides
  commands to install and uninstall the blueprint.

* (Optional) A new ``aether-<blueprint>`` repo defines the Ansible Roles
  and Playbooks required to deploy a new component.

* (Optional) New Roles, Playbooks, and Templates, checked to existing
  component directories under ``deps``, customize existing components
  for integration with the new blueprint. To support blueprint
  independence, these elements are intentionally kept "narrow",
  rather than glommed onto an existing element.

* (Optional) Any additional hardware (beyond the Ansible-managed
  Aether servers) required to support the blueprint.

* (Optional) Automated integration-test coverage verifies that the
  blueprint successfully deploys Aether.

The above list also establishes the requirements for adding new
blueprints to OnRamp. The community is to encourage to contribute (and
maintain) new Aether configurations and deployment scenarios.\ [#]_
The rest of this section documents community-contributed blueprints
to-date; the concluding subsection gives a set of guidelines for
creating new blueprints.

.. [#] Not all possible configurations of Aether require a
       blueprint. There are other ways to add variability, for
       example, by documenting simple ways to modify an existing
       blueprint.  Selecting an alternative ``core.values_file`` is a
       common example.

Finally, because some blueprints include features that are not
compatible with simple configurations like *Quick Start*, it is
sometimes necessary to install/uninstall Aether using a set of narrow
Make targets (e.g., ``5gc-upf-install``) rather than a single broad
target (e.g., ``aether-5gc-install``). Such situations are documented
in the following subsections.

Multiple UPFs
~~~~~~~~~~~~~~~~~~~~~~

The base version of SD-Core includes a single UPF, running in the same
Kubernetes namespace as the Core's control plane. This blueprint adds
the ability to bring up multiple UPFs (each in a different namespace),
requiring the *UPF-to-Slice-to-Device* bindings to be established
manually via the SD-Core webui to activate end-to-end user traffic.
The resulting deployment is then verified using gNBsim.

The Multi-UPF blueprint includes the following:

* Global vars file ``vars/main-upf.yml`` gives the overall
  blueprint specification.

* Inventory file ``hosts.ini`` is identical to that used in the
  :doc:`Emulated RAN </onramp/gnbsim>` section.  Minimally,
  SD-Core runs on one server and gNBsim runs on a second server.
  (The Quick Start deployment, with both SD-Core and gNBsim running
  in the same server, may also work, but is not actively maintained.)

* New make targets, ``5gc-upf-install`` and ``5gc-upf-uninstall``, to
  be executed after the standard SD-Core installation.

* New Ansible role (``upf``) added to ``deps/5gc``, including a new
  UPF-specific template (``upf-5g-values.yaml``).

* The OnRamp integration test suite validates the Multi-UPF
  blueprint.

To use Multi-UPF, first copy the vars file to ``main.yml``:

.. code-block::

   $ cd vars
   $ cp main-upf.yml main.yml

Then edit ``hosts.ini`` and ``vars/main.yml`` to match your local
target servers, and deploy the base system (as in previous sections).
You can also optionally install the monitoring subsystem.

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make gnbsim-install

Note that simapp provisions only the Device Groups and Slices of the
Core values file; the additional Device Group and Slice that bind UEs
to a second UPF are entered manually via the SD-Core webui, as
described below.

At this point you are ready to bring up additional UPFs and bind them
to specific slices and devices. An example configuration that brings
up second UPF is included in the ``upf`` block in the ``core`` section
of ``vars/main.yml``:

.. code-block::

   upf:
      helm:
        local_charts: false
        chart_ref: oci://ghcr.io/omec-project/bess-upf
        chart_version: 6.1.5
      values_file: "deps/5gc/roles/upf/templates/upf-5g-values.yaml"
      instances:
        default:
          ue_ip_pool: "192.168.100.0/24"
        "1":
          access: { ip: "192.168.252.6" }
          core:   { ip: "192.168.250.6" }
          ue_ip_pool: "172.248.0.0/16"

Each entry in ``instances`` is a UPF. The ``default`` instance is the
built-in UPF that comes up as part of SD-Core, and every other
instance (``"1"`` above) is deployed by ``5gc-upf-install`` as its own
release, in namespace ``aether-upf-<name>``. In this example
configuration, each UPF is assigned an address on the ``access`` and
``core`` networks (which default to the same subnets used by the
``default`` UPF), along with the IP address pool for UEs that the UPF
serves. Additional instances can be added by following the same
pattern, each with its own addresses and ``ue_ip_pool``. Each UPF
serves its pool on the DNN given by the instance's ``dnn`` field
(``internet`` by default); set it when an instance serves a slice on
another DNN. A UPF can also be attached to different networks, as
described in
:doc:`Network Details </onramp/network>`. To launch this second UPF,
type:

.. code-block::

   $ make 5gc-upf-install

(Alternatively, ``make aether-add-upfs`` first runs the router step,
which builds any network the new instance needs, and then installs the
UPF. Each additional UPF also gets a systemd unit,
``aether-upf-<name>-routes.service``, carrying its UE pool route and
NAT.)

At this point the new UPF(s) will be running in their own namespaces
(you can verify this using ``kubectl get pods --all-namespaces``), but
no traffic will be directed to them until UEs are assigned to their IP
address pool. Doing so requires manually configuring a second Device
Group, Slice, and UPF binding via the SD-Core webui so that the new IP
address pool is associated with the second UPF.

At this point you can bring up the SD-Core webui and see that a second
slice and a second device group have been mapped onto the second UPF.

Now you are ready to run traffic through both UPFs, which because the
configuration files identified in the ``servers`` block of the
``gnbsim`` section of ``vars/main.yml`` align with the IMSIs bound to
each Device Group (which are bound to each slice, which are in turn
bound to each UPF), the emulator sends data through both UPFs.  To run
the emulation, type:

.. code-block::

   $ make gnbsim-run

To verify that both UPFs were functional, you will need to look at the
``summary.log`` file from both instances of gNBsim:

.. code-block::

   $ docker exec -it gnbsim-1 cat summary.log
   $ docker exec -it gnbsim-2 cat summary.log


SD-RAN (RIC)
~~~~~~~~~~~~~~~~~~~~~~

This blueprint runs SD-Core and SD-RAN's near real-time RIC in tandem,
with RANSIM emulating various RAN elements. (The OnRamp roadmap
includes plans to couple SD-RAN with other virtual and physical RAN
elements, but RANSIM is currently the only option.)

The SD-RAN blueprint includes the following:

* Global vars file ``vars/main-sdran.yml`` gives the overall
  blueprint specification.

* Inventory file ``hosts.ini`` is identical to that used in the Quick
  Start deployment, with both SD-RAN and SD-Core co-located on a
  single server.

* New make targets, ``sdran-install`` and
  ``sdran-uninstall``, to be executed after the standard
  SD-Core installation.

* The ``deps/sdran`` directory defines the Ansible Roles and
  Playbooks required to deploy SD-RAN.

* The OnRamp integration test suite validates the SD-RAN
  blueprint.

To use SD-RAN, first copy the vars file to ``main.yml``:

.. code-block::

   $ cd vars
   $ cp main-sdran.yml main.yml

Then edit ``hosts.ini`` and ``vars/main.yml`` to match your local
target servers, and deploy the base system (as in previous sections),
followed by SD-RAN:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make sdran-install

Use ``kubectl`` to validate that the SD-RAN workload is running, which
should result in output similar to the following:

.. code-block::

   $ kubectl get pods -n sdran
   NAME                             READY   STATUS    RESTARTS   AGE
   onos-a1t-68c59fb46-8mnng         2/2     Running   0          3m12s
   onos-cli-c7d5b54b4-cddhr         1/1     Running   0          3m12s
   onos-config-5786dbc85c-rffv7     3/3     Running   0          3m12s
   onos-e2t-5798f554b7-jgv27        2/2     Running   0          3m12s
   onos-kpimon-555c9fdb5c-cgl5b     2/2     Running   0          3m12s
   onos-topo-6b59c97579-pf5fm       2/2     Running   0          3m12s
   onos-uenib-6f65dc66b4-b78zp      2/2     Running   0          3m12s
   ran-simulator-5d9465df55-p8b9z   1/1     Running   0          3m12s
   sd-ran-consensus-0               1/1     Running   0          3m12s
   sd-ran-consensus-1               1/1     Running   0          3m12s
   sd-ran-consensus-2               1/1     Running   0          3m12s

Note that the SD-RAN workload includes RANSIM as one of its pods;
there is no separate "run simulator" step as is the case with gNBsim.
To validate that the emulation ran correctly, query the ONOS CLI as
follows:

Check ``onos-kpimon`` to see if 6 cells are present:

.. code-block::

   $ kubectl exec -it deployment/onos-cli -n sdran -- onos kpimon list metrics

Check ``ran-simulator`` to see if 10 UEs and 6 cells are present:

.. code-block::

   $ kubectl exec -it deployment/onos-cli -n sdran -- onos ransim get cells
   $ kubectl exec -it deployment/onos-cli -n sdran -- onos ransim get ues

Check ``onos-topo`` to see if ``E2Cell`` is present:

.. code-block::

   $ kubectl exec -it deployment/onos-cli-n sdran -- onos topo get entity -v

UERANSIM
~~~~~~~~~~~~~~~~~~~~~~

This blueprint runs UERANSIM in place of gNBsim, providing a second
way to direct workload at SD-Core. Of particular note, UERANSIM runs
``iperf3``, making it possible to measure UPF throughput. (In
contrast, gNBsim primarily stresses the Core's Control Plane.)

The UERANSIM blueprint includes the following:

* Global vars file ``vars/main-ueransim.yml`` gives the overall
  blueprint specification.

* Inventory file ``hosts.ini`` needs to be modified to identify the
  server that is to run UERANSIM. Currently, a second server is
  needed, as UERANSIM and SD-Core cannot be deployed on the same
  server. As an example, ``hosts.ini`` might look like this:

.. code-block::

   [all]
   node1  ansible_host=10.76.28.113 ansible_user=aether ansible_password=aether ansible_sudo_pass=aether
   node2  ansible_host=10.76.28.115 ansible_user=aether ansible_password=aether ansible_sudo_pass=aether

   [master_nodes]
   node1

   [worker_nodes]
   #node2

   [ueransim_nodes]
   node2

* New make targets, ``ueransim-install``,
  ``ueransim-run``, and ``ueransim-uninstall``, to be
  executed after the standard SD-Core installation.

* The ``deps/ueransim`` directory defines the Ansible Roles and
  Playbooks required to deploy UERANSIM. It also contains
  configuration files for the emulator.

* The UERANSIM blueprint remains part of OnRamp and can be deployed
  manually to exercise the user plane from the emulated UE, but it is
  not currently covered by the GitHub Actions workflow set.

To use UERANSIM, first copy the vars file to ``main.yml``:

.. code-block::

   $ cd vars
   $ cp main-ueransim.yml main.yml

Then edit ``hosts.ini`` and ``vars/main.yml`` to match your local
target servers, and deploy the base system (as in previous sections),
followed by UERANSIM:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make ueransim-install
   $ make ueransim-run

The last step actually starts UERANSIM, configured according to the
specification given in files ``custom-gnb.yaml`` and
``custom-ue.yaml`` located in ``deps/ueransim/config``. Make target
``ueransim-run`` can be run multiple times, where doing so
reflects any recent edits to the config files. More information about
UERANSIM can be found on `GitHub
<https://github.com/aligungr/UERANSIM>`__, including how to set up the
config files.

Finally, since the main value of UERANSIM is to measure user plane
throughput, you may want to play with the UPF's Quality-of-Service
parameters, as defined in
``deps/5gc/roles/core/templates/sdcore-5g-values.yaml``. Specifically,
see both the UE-level settings associated with ``ue-dnn-qos`` and the
slice-level settings associated with ``slice_rate_limit_config``.

Physical eNBs
~~~~~~~~~~~~~~~~~~

Aether OnRamp is geared towards 5G, but it does support physical eNBs,
including 4G-based versions of both SD-Core and AMP.  The 4G blueprint
has been demonstrated with `SERCOMM's 4G/LTE CBRS Small Cell
<https://wiki.aetherproject.org/display/HOME/Certified+Hardware>`__.
The blueprint uses all the same Ansible machinery outlined in earlier
sections, but starts with a variant of ``vars/main.yml`` customized
for running physical 4G radios:

.. code-block::

   $ cd vars
   $ cp main-eNB.yml main.yml

Assuming that starting point, the following outlines the key
differences from the 5G case:

* There is a 4G-specific repo, which you can find in ``deps/4gc``.

* The ``core`` section of ``vars/main.yml`` specifies a 4G-specific values file:

  ``values_file: "deps/4gc/roles/core/templates/radio-4g-values.yaml"``

* The ``amp`` section of ``vars/main.yml`` specifies that 4G-specific
  dashboards get loaded into the Monitoring service:

  ``monitor_dashboard:  "deps/amp/roles/monitor-load/templates/4g-monitor"``

* You need to edit the 4G-specific values file used to configure
  SD-Core with details for the 4G SIM cards you use:

  ``deps/4gc/roles/core/templates/radio-4g-values.yaml``

* There are 4G-specific Make targets for SD-Core (e.g., ``make
  aether-4gc-install`` and ``make aether-4gc-uninstall``), but the
  Make targets for AMP (e.g., ``make aether-amp-install`` and ``make
  aether-amp-uninstall``) work unchanged in both 4G and 5G.

The Quick Start and Emulated RAN (gNBsim) deployments are for 5G only,
but revisiting the previous sections—substituting the above for their
5G counterparts—serves as a guide for deploying a 4G blueprint of
Aether.  Note that the network is configured in exactly the same way
for both 4G and 5G. This is because SD-Core's implementation of the
UPF is used in both cases.

Enable SR-IOV and DPDK
~~~~~~~~~~~~~~~~~~~~~~~~~~

UPF performance can be improved by enabling SR-IOV and DPDK. This
blueprint supports both optimizations, where the former depends on the
server NIC(s) being SR-IOV capable. Before getting to the blueprint
itself, we note the following hardware-related prerequisites.

* Make sure virtualization and VT-d parameters are enabled in the BIOS.

* Make sure enough ``hugepage`` memory has been allocated and
  ``iommu`` is enabled. These changes can be made by updating
  ``/etc/default/grub``:

  .. code-block::

    GRUB_CMDLINE_LINUX="intel_iommu=on iommu=pt default_hugepagesz=1G hugepagesz=1G hugepages=32 transparent_hugepage=never"

  Note that the number of ``hugepages`` must be two times the number
  of UPF Instances.  Once the file is updated, apply the changes by running:

  .. code-block::

    $ sudo update-grub
    $ sudo reboot

  Verify the allocated ``hugepages`` using the following command:

  .. code-block::

    $ cat /proc/meminfo | grep HugePages
    AnonHugePages:         0 kB
    ShmemHugePages:        0 kB
    FileHugePages:         0 kB
    HugePages_Total:      32
    HugePages_Free:       32
    HugePages_Rsvd:        0
    HugePages_Surp:        0

* Create the required VF devices, where a minimum of two is required
  for each UPF. Using ``ens801f0`` as an example VF interface, this is
  done as follows:

  .. code-block::

    $ echo 2 > /sys/class/net/ens801f0/device/sriov_numvfs

  Retrieve the PCI address for the newly created VF devices using
  the following command:

  .. code-block::

    $ ls -l /sys/class/net/ens801f0/device/virtfn*

* Download ``dpdk-devbind.py`` to use the binding tool:

  .. code-block::

    $ wget https://raw.githubusercontent.com/DPDK/dpdk/main/usertools/dpdk-devbind.py -O dpdk-devbind.py
    $ chmod +x dpdk-devbind.py

* Bind the VF devices to the ``vfio-pci`` driver as follows:

  .. code-block::

    $ ./dpdk-devbind.py -b vfio-pci 0000:b1:01.0
    $ ./dpdk-devbind.py -b vfio-pci 0000:b1:01.1

Returning to the OnRamp blueprint, it includes the following:

* Global vars file ``vars/main-sriov.yml`` gives the overall blueprint
  specification.

* Inventory file ``hosts.ini`` is identical to that used throughout
  this Guide. There are no additional node groups.

* Standard SD-Core values templates now render the built-in UPF for
  either ``af_packet`` or ``dpdk`` mode based on ``core.upf.mode``.

* The default ``5gc-install`` target already includes the router and
  core steps needed for the DPDK blueprint.

* When ``core.upf.mode`` is set to ``dpdk``, the 5GC core and
  additional UPF install roles validate that the interface the UPF's
  ``access`` and ``core`` networks sit on has at least two VFs bound to
  the ``vfio-pci`` driver before deploying the UPF workload.

* Integration tests require SR-IOV capable servers, and so have not
  been automated as part of the integration test suite.

To use SR-IOV and DPDK, first copy the vars file to ``main.yml``:

.. code-block::

   $ cd vars
   $ cp main-sriov.yml main.yml

You will see the main difference in the ``upf`` block of the ``core``
section:

.. code-block::

    upf:
      mode: dpdk                         # Options: af_packet or dpdk
      # If mode set to 'dpdk':
      #    - make sure at least two VF devices are created out of the interface
      #      the access and core networks sit on, bound to the vfio-pci driver.
      #    - the SR-IOV pools default to intel.com/intel_sriov_vfio_access and
      #      intel.com/intel_sriov_vfio_core; override them with
      #      core.networks.access.resource_name / core.networks.core.resource_name.

Note the VF device requirement in the ``upf`` block comments. The
``core`` block continues to point at the standard SD-Core values file,
which now renders either the ``af_packet`` or DPDK/SR-IOV UPF settings
based on ``core.upf.mode``:

.. code-block::

    values_file: "deps/5gc/roles/core/templates/sdcore-5g-values.yaml"

Deploying this blueprint involves invoking the following sequence of
Make targets:

.. code-block::

    $ make k8s-install
    $ make 5gc-install

The ``5gc-install`` target runs the router step before deploying the
core. When ``core.upf.mode`` is set to ``dpdk``, OnRamp renders the UPF
for SR-IOV/DPDK and checks that the interface the UPF's networks sit
on has at least two VFs bound to ``vfio-pci`` before deploying the
workload.

Two details of the SR-IOV resource pools are worth knowing. If the
``access`` and ``core`` networks' ``resource_name`` values are
different (the default), the chart pins the access and core sides to
``vf 0`` and ``vf 1`` specifically, so those two VFs must be bound to
``vfio-pci`` and have non-zero MAC addresses. If the two values are the
same, both sides share one pool exposing every ``vfio-pci``-bound VF on
the interface, so *all* of those VFs must have non-zero MAC addresses.
In ``dpdk`` mode both sides of a UPF must be on the same interface.


OAI 5G RAN
~~~~~~~~~~~~~~~~~~~~

Aether can be configured to work with the open source gNB from OAI.
The blueprint runs in either simulation mode or with a USRP
software-defined radio connecting wirelessly to one or more
off-the-shelf UEs. (OAI also supports USRP-based UEs, but this
blueprint does not currently support that option; you need to deploy
such a UE separately.)

The following assumes familiarity with the OAI 5G RAN stack, but it is
**not** necessary to separately install the OAI stack. OnRamp installs
both the Aether Core and the OAI RAN, plus the networking needed to
interconnect the two.

.. _reading_oai:
.. admonition:: Further Reading

   `Open Air Interface 5G
   <https://gitlab.eurecom.fr/oai/openairinterface5g/>`__.

The blueprint includes the following:

* Global vars file ``vars/main-oai.yml`` gives the overall blueprint
  specification.

* Inventory file ``hosts.ini`` uses label ``[oai_nodes]`` to denote
  the server(s) that host the gNB and (when configured in simulation
  mode) the UE. As with gNBsim, ``[oai_nodes]`` can identify the same
  server as Kubernetes (where the 5G Core runs). Another possible
  configuration is to co-locate the gNB and UE on one server, with the
  5G Core running on a separate server. (Although not necessary in
  principle, the current playbooks require the gNB and simulated UE be
  located on the same server.)

* New make targets, ``oai-gnb-install`` and ``oai-gnb-uninstall``, to
  be executed along with the standard SD-Core installation (see  below).
  When running a simulated UE, targets ``oai-uesim-start`` and
  ``oai-uesim-stop`` are also available.

* The ``deps/oai`` directory defines the Ansible Roles and Playbooks
  required to deploy the OAI gNB.

* The OnRamp integration test suite validates the OAI 5G
  blueprint in simulation mode, but the blueprint
  has also been validated with USRP X310.

To use an OAI gNB, first copy the vars file to ``main.yml``:

.. code-block::

   $ cd vars
   $ cp main-oai.yml main.yml

You will see the main difference is the addition of the ``oai``
section:

.. code-block::

   oai:
     docker:
       container:
         gnb_image: oaisoftwarealliance/oai-gnb:develop
         ue_image: oaisoftwarealliance/oai-nr-ue:develop
       network:
         data_iface: ens18
         name: public_net
         subnet: "172.20.0.0/16"
         bridge:
           name: rfsim5g-public
     simulation: true
     servers:
       0:
         gnb_conf: deps/oai/roles/gNb/templates/gnb.sa.band78.fr1.106PRB.usrpb210.conf
         gnb_ip: "172.20.0.2"
         ue_conf: deps/oai/roles/uEsimulator/templates/ue.conf

Variable ``simulation`` is set to ``true`` by default, causing OnRamp
to deploy the simulated UE.  When set to ``false``, the simulated UE
is not deployed and it is instead necessary to configure the USRP and
a physical UE.

Note that instead of downloading and compiling the latest OAI
software, this blueprint pulls in the published images for both the
gNB and UE, corresponding to variables
``docker.container.gnb_image`` and ``docker.container.ue_image``,
respectively. If you plan to modify the OAI software, you will need to
change these values accordingly. See the :doc:`Development Support
</onramp/devel>` section for guidance.

The ``network`` block of the ``oai`` section configures the necessary
tunnels so the gNB can connect to the Core's user and control planes.
Variable ``network.data_iface`` needs to be modified in the same way
as in the ``core`` and ``gnbsim`` sections of ``vars/main.yml``, as
described throughout this Guide.

Note: we can deploy multiple OAI gNB's simultaneously by adding as
many servers under ``oai.servers`` section.

The path names associated with variables ``gnb_conf`` and
``ue_conf`` are OAI-specific configuration files. The two
given by default are for simulation mode. The template directory for
the ``gNb`` role also includes a configuration file for when the USRP
X310 hardware is to be deployed; edit variable ``gnb_conf``
to point to that file instead. If you plan to use some other OAI
configuration file, note that the following two variables in the ``AMF
parameters`` section need to be modified to work with the Aether Core:

.. code-block::

   amf_ip_address = ({ ipv4 = "{{ core.amf.ip }}"; });

   GNB_IPV4_ADDRESS_FOR_NG_AMF  = "{{oai.gnb.ip}}/24";

The ``core`` section of ``vars/main.yml`` is similar to that used in
other blueprints, with two variable settings of note. First,
``networks.access.ran_subnet`` is set to ``"172.20.0.0/16"`` and not the empty string
(``""``). As a general rule, ``core.networks.access.ran_subnet`` is set to the empty
string whenever a physical gNB is on the same L2 network as the Core,
but in the case of an OAI-based gNB, the RAN stack runs in a
Macvlan-connected Docker container, and so the variable is set to
``"172.20.0.0/16"``.  (This is similar to how OnRamp configures the
Core for an emulated gNB using gNBsim.)

Second, variable ``values_file`` is set to
``"deps/5gc/roles/core/templates/sdcore-5g-values.yaml"`` by default,
meaning simulated UEs uses the same PLMN and IMSI range as gNBsim.
When deploying with physical UEs, it is necessary to replace that
values file with one that matches the SIM cards you plan to use. One
option is to reuse the values file also used by the :doc:`Physical RAN
</onramp/gnb>` blueprint, meaning you would set the variable as:

.. code-block::

   values_file: "deps/5gc/roles/core/templates/sdcore-5g-values.yaml"

That file should be edited, as necessary, to match your configuration.

To deploy the OAI blueprint in simulation mode, run the following:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make oai-gnb-install
   $ make oai-uesim-start

To deploy the OAI blueprint with a software-defined radio and physical
UE, first configure the USRP hardware as described in the USRP Hardware
Manual.

.. _reading_usrp:
.. admonition:: Further Reading

  `USRP Hardware Manual <https://files.ettus.com/manual/page_usrp_x3x0.html>`__.

Of particular note, you need to select whether the device is to
connect to the Aether Core using its 1-GigE or 10-GigE interface, and
make sure the OAI configuration file (corresponding to
``gnb.conf_file``) sets the ``sd_addrs`` variable to match the
interface you select. You also need to make sure the PLMN-related
values in the files specified by ``core.values_file`` and
``gnb.conf_file`` (along with the SIM cards you burn) are
consistent. Once ready, run the following Make targets:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make oai-gnb-install

The :doc:`Physical RAN </onramp/gnb>` section of this Guide can be
helpful in debugging the end-to-end setup, even though the gNB details
are different.

srsRAN 5G
~~~~~~~~~~~~~~~~~~~~

Aether can be configured to work with the open source gNB from srsRAN.
The blueprint supports the deployment of srsRAN in simulation mode, along
with USRP radios or in 7.2 split (DPDK mode) to connect to radio units (RUs).

The following assumes familiarity with the srsRAN 5G stack, but it is
**not** necessary to separately install the srsRAN stack. OnRamp
installs both the Aether Core and srsRAN, plus the networking needed
to interconnect the two.

.. _reading_srsran:
.. admonition:: Further Reading

   `srsRAN
   <https://docs.srsran.com/projects/project/en/latest/#>`__.

The blueprint includes the following:

* Global vars file ``vars/main-srsran.yml`` gives the overall blueprint
  specification.

* Inventory file ``hosts.ini`` uses label ``[srsran_nodes]`` to denote
  the server(s) that host the gNB and (when configured in simulation
  mode) the UE. The srsRAN blueprint installs the gNB and UE on one
  server, with the 5G Core running on a separate server. (Although not
  necessary in principle, the current playbooks require the gNB and
  simulated UE be located on the same server.)

* New make targets, ``srsran-gnb-install`` and ``srsran-gnb-uninstall``, to
  be executed along with the standard SD-Core installation (see  below).
  When running a simulated UE, targets ``srsran-uesim-start`` and
  ``srsran-uesim-stop`` are also available.

* The ``deps/srsran`` directory defines the Ansible Roles and
  Playbooks required to deploy the srsRAN gNB.

* The OnRamp integration test suite validates the srsRAN 5G
  blueprint in simulation mode.

To use an srsRAN gNB, first copy the vars file to ``main.yml``:

.. code-block::

   $ cd vars
   $ cp main-srsran.yml main.yml

You will see the main difference is the addition of the ``srsran``
section:

.. code-block::

   srsran:
     docker:
       container:
         gnb_image: aetherproject/srsran-gnb:rel-1.1.0
         ue_image: aetherproject/srsran-ue:rel-1.1.0
       network:
         name: host
         bridge:
           name: rfsim5g-public
     simulation: true
     servers:
       0:
         gnb_conf: deps/srsran/roles/gNB/templates/gnb_zmq.yaml
         gnb_ip: "172.20.0.2"
         ue_conf: deps/srsran/roles/uEsimulator/templates/ue_zmq.conf

Variable ``simulation`` is set to ``true`` by default, causing OnRamp
to deploy the simulated UE.  When set to ``false``, the simulated UE
is not deployed.

Note that instead of downloading and compiling the latest srsRAN
software, this blueprint pulls in the published images for both the
gNB and UE, corresponding to variables
``docker.container.gnb_image`` and ``docker.container.ue_image``,
respectively. If you plan to modify the srsRAN software, you will need to
change these values accordingly. See the :doc:`Development Support
</onramp/devel>` section for guidance.

The ``network`` block of the ``srsran`` section configures the necessary
tunnels so the gNB can connect to the Core's user and control planes.

The path names associated with variables ``gnb_conf`` and
``ue_conf`` are srsRAN-specific configuration files. The two
given by default are for simulation mode.

Note: we can deploy multiple srsRAN gNB's simultaneously by adding
as many servers under ``srsran.servers`` section.

The ``core`` section of ``vars/main.yml`` is similar to that used in
other blueprints, with two variable settings of note. First,
set ``networks.access.ran_subnet`` to proper ran subnet as per your setup.
As a general rule, ``core.networks.access.ran_subnet`` is set to the empty(``""``)
string whenever a physical gNB is on the same L2 network as the Core.

Second, variable ``values_file`` is set to
``"deps/5gc/roles/core/templates/sdcore-5g-values.yaml"`` by default,
meaning simulated UEs uses the same PLMN and IMSI range as gNBsim.
When deploying with physical UEs, it is necessary to replace that
values file with one that matches the SIM cards you plan to use. One
option is to reuse the values file also used by the :doc:`Physical RAN
</onramp/gnb>` blueprint, meaning you would set the variable as:

.. code-block::

   values_file: "deps/5gc/roles/core/templates/sdcore-5g-values.yaml"

That file should be edited, as necessary, to match your configuration.

To deploy the srsRAN blueprint in simulation mode, run the following:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make srsran-gnb-install
   $ make srsran-uesim-start

OCUDU
~~~~~~~~~~~~~~~~~~~~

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
to change these values accordingly. See the :doc:`Development Support
</onramp/devel>` section for guidance.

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

Non-3GPP Interworking Function
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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
         n3iwf_ip: "172.20.0.2"
         n2_ip: "172.20.0.2"
         n3_ip: "172.20.0.2"
         nwu_ip: "192.168.200.1/24"


Note that instead of downloading and compiling the latest N3IWF
software, this blueprint pulls in the published image corresponding
to variable ``docker.container.image``. If you plan to modify the N3IWF
software, you will need to change these values accordingly. See the
:doc:`Development Support </onramp/devel>` section for guidance.

The ``network`` block of the ``n3iwf`` section is meant to use the host's
network so the N3IWF can connect to the SD Core's user and control planes.

Note that the blueprint supports the deployment of multiple containerized
N3IWF instances and each instance is indicated as an index in the ``servers``
section.

The path names associated with variables ``conf_file`` is n3iwf-specific
configuration file that includes parameters such as PLMN, TAC, etc.

The ``core`` section of ``vars/main.yml`` is similar to that used in
other blueprints, with two variable settings of note. First,
set ``networks.access.ran_subnet`` to proper ran subnet as per your setup.

Second, variable ``values_file`` is set to
``"deps/5gc/roles/core/templates/sdcore-5g-values.yaml"`` by default,
meaning simulated (N3IW)UEs use the same PLMN and IMSI range as gNBsim.
When deploying with physical UEs, it is necessary to replace that
values file with one that matches the SIM cards you plan to use. One
option is to reuse the values file also used by the :doc:`Physical RAN
</onramp/gnb>` blueprint, meaning you would set the variable as:

.. code-block::

   values_file: "deps/5gc/roles/core/templates/sdcore-5g-values.yaml"

That file should be edited, as necessary, to match your configuration.

To deploy the N3IWF blueprint, run the following:

.. code-block::

   $ make k8s-install
   $ make 5gc-install
   $ make n3iwf-install

Note that you need a UE that supports non-3GPP interworking.

IMS (VoNR)
~~~~~~~~~~~~~~~~~~~~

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
       chart_version: 0.0.3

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

Override Default N3 Subnet
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

By default, OnRamp manages an isolated subnet (``192.168.252.0/24``)
for the N3 interface. This prevents attaching gNBs on multiple subnets
and/or on subnets that are multiple hops away. This section describes
how to override this setting. It is not technically a self-contained
blueprint, but rather, a configuration option that can be applied to
any of the blueprints defined in this section.

The override replaces the ``access`` network with one on the server's
own subnet whose gateway is an external router, rather than this
server. This is done by setting ``core.networks.access.gateway`` to
the router's address (the default, ``host``, makes the server the
gateway on an isolated subnet). The UPF's N3 interface is then
configured from the same subnet as the server's interface, which is
the one carrying the default route unless ``core.networks.access.iface``
says otherwise. For example, suppose the server's interface
corresponds to subnet 10.21.61.0/24, whose router is 10.21.61.1, and
the gNB is on subnet 10.202.1.0/24. Configure the parameters as
follows:

.. code-block::

   core:
     networks:
       access:
         subnet: "10.21.61.0/24"
         gateway: "10.21.61.1"           # the router's address; OnRamp configures nothing on the host
         ran_subnet: "10.202.1.0/24"     # the gNB network
     upf:
       instances:
         default:
           access:
             ip: "10.21.61.12"           # same subnet as the server's interface
           ue_ip_pool: "192.168.100.0/24"

To connect multiple gNBs on different subnets, you must also modify
the specified values file (e.g.,
``deps/5gc/roles/core/templates/sdcore-5g-values.yaml``) to add the
necessary routes. For example, if a second gNB is on 10.203.1.0/24,
then add the route as follows:

.. code-block::

   config:
     upf:
       routes:
         - to: {{ ansible_default_ipv4.address }}
           via: 169.254.1.1
         - to: 10.203.1.0/24
           via: 10.203.1.1

Guidelines for Blueprints
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Blueprints define alternate "on ramps" for using Aether. They are
intended to provide users with different starting points, depending on
the combination of features they are most interested in. The intent is
also that users eventually "own" their own customized blueprint, for
example by combining features from more than one of the set
distributed with OnRamp. Not all such combinations are valid, and not
all valid combinations have been been tested.  This is why there is
not currently one uber-blueprint that satisfies all requirements.

Users are encourage to contribute new blueprints to the official
release, for example by adding one or more new features/capabilities,
or possibly by demonstrating how to deploy a different combination of
existing features. In addition to meeting the general definition of a
blueprint (as introduced in the introduction to this section), we
recommend the following guidelines.

* Use Ansible best-practices for defining playbooks. This means using
  Ansible plugins rather than invoking shell scripts, whenever
  possible.

* Avoid embedding configuration parameters in Ansible playbooks.
  Such parameters should be collected in either ``vars/main-<blueprint>.yml``
  or a component-specific configuration file, depending on their
  purpose (see next item).

* Avoid exposing too many variables in
  ``vars/main-<blueprint>.yml``. Their main purpose is to direct how
  Ansible deploys Aether, and not to configure the individual
  subsystems of a given deployment. The latter details are best
  defined in component-specific configuration files (e.g., values
  override files), which can then be referenced by
  ``vars/main-<blueprint>.yml``. The exception is variables that
  enable/disable a particular feature. A good example is
  ``oai.simulation``.

* Keep blueprints narrow. One of their main values is to document (in
  code) how a particular feature is enabled and configured. Introduce
  new roles to keep playbooks narrow.  Introduce new values override
  files (and other config files) to keep each configuration narrow.
  Introduce new ``vars/main-<blueprint>.yml`` files to document how a
  single feature is deployed. The exception is "combo" blueprints that
  combine multiple existing features (already enabled by
  single-feature blueprints) to deploy a comprehensive solution.
