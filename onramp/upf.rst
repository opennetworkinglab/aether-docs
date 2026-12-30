Multiple UPFs
----------------------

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
        chart_version: 6.2.2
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

   $ make aether-gnbsim-run

To verify that both UPFs were functional, you will need to look at the
``summary.log`` file from both instances of gNBsim:

.. code-block::

   $ docker exec -it gnbsim-1 cat summary.log
   $ docker exec -it gnbsim-2 cat summary.log
