OAI 5G RAN
--------------------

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
as in the ``gnbsim`` section of ``vars/main.yml``, as described
throughout this Guide. (The ``core`` section no longer has a
``data_iface``: the Core uses the interface carrying the server's
default route unless ``core.networks.<name>.iface`` names another; see
:ref:`UPF Networking <upf-networking>`.)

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
