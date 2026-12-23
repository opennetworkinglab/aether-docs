Make Targets
------------

OnRamp executes blueprints through a set of Make Targets.  The
following table identifies the Aether-wide targets used by the
Quick Start Blueprint.

.. list-table::
   :widths: 25 50
   :header-rows: 1

   * - Target
     - Description
   * - `aether-k8s-install`
     - Install RKE2 and Helm.
   * - `aether-k8s-uninstall`
     - Uninstall RKE2 Kubernetes and Helm.
   * - `aether-5gc-install`
     - Install 5G Core workload; includes bridges for networking, the MongoDB and Kafka operators, and (if needed) a default StorageClass.
   * - `aether-5gc-uninstall`
     - Uninstall 5G Core workload; includes bridges for networking, the MongoDB and Kafka operators, and Strimzi CRDs.
   * - `aether-5gc-reset`
     - Delete and reinstall 5G Core workload; leaves network bridges untouched.
   * - `aether-gnbsim-install`
     - Install gNBsim containers.
   * - `aether-gnbsim-uninstall`
     - Uninstall gNBsim containers.
   * - `aether-gnbsim-run`
     - Run gNBsim containers; may rerun multiple times without reinstalling.
   * - `aether-amp-install`
     - Installs and initializes the Monitoring workload.
   * - `aether-amp-uninstall`
     - Uninstalls the Monitoring workload.

Other blueprints define component-specific targets, as listed in the
following table. (The Aether-wide targets can also be used for all
other blueprints.)

**All Blueprints**

.. list-table::
   :widths: 25 50

   * - `amp-monitor-install`
     - Install Monitor workload.
   * - `amp-monitor-load`
     - Load dashboard panels into Monitor; assumes Monitor already deployed.
   * - `amp-monitor-uninstall`
     - Uninstall Monitor workload.

**SD-RAN Blueprint**

.. list-table::
   :widths: 25 50

   * - `sdran-install`
     - Install SD-RAN workload; assumes Core already deployed.
   * - `sdran-uninstall`
     - Uninstall SD-RAN workload.

**UERANSIM Blueprint**

.. list-table::
   :widths: 25 50

   * - `ueransim-install`
     - Install UERANSIM emulated RAN; assumes Core already deployed.
   * - `ueransim-uninstall`
     - Uninstall UERANSIM emulated RAN.
   * - `ueransim-run`
     - Run UERANSIM UE to generate User Plane traffic for the Core.

**OAI 5G RAN Blueprint**

.. list-table::
   :widths: 25 50

   * - `oai-gnb-install`
     - Install container running OAI 5G RAN radio; assumes Core already deployed.
   * - `oai-gnb-uninstall`
     - Uninstall OAI 5G RAN container.
   * - `oai-uesim-start`
     - Start container running OAI simulated UE.
   * - `oai-uesim-stop`
     - Stop container running OAI simulated UE.

**srsRAN 5G Blueprint**

.. list-table::
   :widths: 25 50

   * - `srsran-gnb-install`
     - Install container running srsRAN 5G radio; assumes Core already deployed.
   * - `srsran-gnb-uninstall`
     - Uninstall srsRAN 5G radio container.
   * - `srsran-uesim-start`
     - Start container running srsRAN simulated UE.
   * - `srsran-uesim-stop`
     - Stop container running srsRAN simulated UE.

**OCUDU Blueprint**

.. list-table::
   :widths: 25 50

   * - `ocudu-gnb-install`
     - Install Docker prerequisites, apply OCUDU routing, and start the OCUDU gNB; assumes Core already deployed.
   * - `ocudu-gnb-uninstall`
     - Uninstall OCUDU gNB container.
   * - `ocudu-gnb-start`
     - Start the OCUDU gNB directly after running the Docker CPU preflight and, when enabled, the same DPDK readiness gate exposed by `ocudu-dpdk-status`.
   * - `ocudu-gnb-stop`
     - Stop the OCUDU gNB container without undoing the OCUDU routing changes.
   * - `ocudu-dpdk-install`
     - Prepare DPDK prerequisites on OCUDU RU hosts before starting a DPDK-enabled gNB. This step may reboot the host and installs the persistent `vf-bootstrap.service` used to restore VF state across reboots.
   * - `ocudu-dpdk-status`
     - Report whether each DPDK-enabled OCUDU host is ready for gNB startup. `ocudu-gnb-start` and `ocudu-gnb-install` already enforce this same readiness gate.
   * - `ocudu-dpdk-verify`
     - Verify the live DPDK host state, including services, `vf-bootstrap.service`, hugepages, and VF binding. This is a stronger check than the readiness gate used by `ocudu-gnb-start`.
   * - `ocudu-uesim-start`
     - Start container running the simulated srsRAN UE for OCUDU.
   * - `ocudu-uesim-stop`
     - Stop container running the simulated srsRAN UE for OCUDU.

**N3IWF Blueprint**

.. list-table::
   :widths: 25 50

   * - `n3iwf-install`
     - Install N3IWF; assumes Core already deployed.
   * - `n3iwf-uninstall`
     - Uninstall N3IWF; keeps its private key and certificate.
   * - `n3iwf-start`
     - Start N3IWF, or apply a changed configuration to a running one.
   * - `n3iwf-stop`
     - Stop N3IWF.
   * - `n3iwue-install`
     - Install N3IWUE and attach it to the Core; assumes N3IWF already deployed.
   * - `n3iwue-uninstall`
     - Deregister and remove N3IWUE, including its image.
   * - `n3iwue-start`
     - Start N3IWUE, or restart it with a changed configuration.
   * - `n3iwue-stop`
     - Deregister and stop N3IWUE.
   * - `n3iwue-test`
     - Ping through the N3IWF and the UPF from N3IWUE.

**IMS Blueprint**

.. list-table::
   :widths: 25 50

   * - `aether-ims-install`
     - Install the IMS in namespace `ims` (alias of `ims-install`); assumes Core already deployed with `core.ims` set.
   * - `aether-ims-uninstall`
     - Uninstall the IMS and delete namespace `ims`, including the PyHSS subscriber database (alias of `ims-uninstall`).
   * - `ims-reset`
     - Uninstall and reinstall the IMS.

**Multi-UPF Blueprint**

.. list-table::
   :widths: 25 50

   * - `5gc-upf-install`
     - Install additional UPF pods; assumes Core already deployed.
   * - `5gc-upf-uninstall`
     - Uninstall additional UPF pods.

**Development**

.. list-table::
   :widths: 25 50

   * - `gnbsim-reset`
     - Stop and restart gNBsim containers; leaves network bridges untouched.
   * - `5g-test`
     - Reset both the 5G Core and gNBsim, then run gNBsim; assumes both already deployed.
   * - `5g-core-test`
     - Reset the 5G Core, then run gNBsim; assumes both already deployed.
   * - `5g-gnbsim-test`
     - Reset gNBsim, then run it; assumes Core and gNBsim already deployed.

See :doc:`Development Support </onramp/devel>` for how these targets
are used.
