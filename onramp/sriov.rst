Enable SR-IOV and DPDK
--------------------------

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
