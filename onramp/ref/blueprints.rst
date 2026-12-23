Blueprint Specification
-----------------------

The specification for every Aether blueprint is anchored in an Ansible
variable file (e.g., ``vars/main-<blueprint>.yml``).

The blueprint names in the first column of the following table link
the relevant OnRamp documentation. The vars files can be found in the
`aether-onramp <https://github.com/opennetworkinglab/aether-onramp>`__
repo.


.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Vars File
     - Description
   * - :doc:`Quick Start </onramp/start>`
     - `main-quickstart.yml`
     - Minimal configuration running in a single server or VM.
   * - :doc:`gNBsim </onramp/gnbsim>`
     - `main-gnbsim.yml`
     - Scalable 5G Control Plane workload from gNBsim directed at 5G Core.
   * - :doc:`Physical gNB </onramp/gnb>`
     - `main-gNB.yml`
     - Physical 5G small cell radio connected to 5G Core; demonstrated with
       MOSO CANOPY 5G indoor small cell.
   * - :doc:`Multiple UPFs </onramp/upf>`
     - `main-upf.yml`
     - Instantiate multiple UPFs and bind them to distinct Slices.
   * - :doc:`SD-RAN (RIC) </onramp/sdran>`
     - `main-sdran.yml`
     - SD-RAN (with RANSIM traffic) connected to 5G Core.
   * - :doc:`UERANSIM </onramp/ueransim>`
     - `main-ueransim.yml`
     - UERANSIM (with ``iperf`` traffic) connected to 5G Core.
   * - :doc:`SR-IOV/DPDK </onramp/sriov>`
     - `main-sriov.yml`
     - 5G Core with `core.upf.mode` set to `dpdk`, enabling SR-IOV and DPDK optimizations for the user plane.
   * - :doc:`OAI 5G RAN </onramp/oai>`
     - `main-oai.yml`
     - OAI software radio connected to 5G Core.
   * - :doc:`srsRAN 5G </onramp/srsran>`
     - `main-srsran.yml`
     - srsRAN software radio connected to 5G Core. Superseded by
       OCUDU; no new improvements are being made to this blueprint.
   * - :doc:`OCUDU </onramp/ocudu>`
     - `main-ocudu.yml`
     - OCUDU software radio connected to 5G Core, with support for
       simulated UE, UHD-backed radios, and split 7.2 RU deployments.
   * - :doc:`N3IWF </onramp/n3iwf>`
     - `main-n3iwf.yml`
     - N3IWF connected to 5G Core to provide internet access to non-3GPP devices,
       with a UE (N3IWUE) to test it.
   * - :doc:`IMS (VoNR) </onramp/ims>`
     - `main-ims.yml`
     - IMS deployed in the Core's Kubernetes cluster, with the Core configured
       to serve it (``ims`` DNN, P-CSCF address, and AF for call QoS).
   * - :doc:`Physical eNB </onramp/enb>`
     - `main-eNB.yml`
     - *(No longer maintained.)* Physical 4G small cell radio connected to
       4G Core; demonstrated with Sercomm indoor small cell.
