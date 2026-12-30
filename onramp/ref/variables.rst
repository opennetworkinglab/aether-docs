Ansible Variables
-----------------

The Ansible ``vars/main-<blueprint>.yml`` file associated with each
blueprint defines the high-level parameters used to configure Aether.
The following identifies the key variables users are likely to modify;
the list is not comprehensive.

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Variable
     - Default
     - Description
   * - `core.networks.access.ran_subnet`
     - `172.20.0.0/16`
     - Overlay subnet connecting Core to RAN when gNBs run in a container; set to empty string ("") to derive it from the access interface when gNBs are directly connected to the server's physical network. Also accepts a list when gNBs sit on more than one routed network, each entry a CIDR or ``{subnet, gateway}`` for a network behind a router other than the access gateway; see :ref:`UPF Networking <upf-networking>`.
   * - `core.networks.<name>`
     - `access`, `core` (optional)
     - Networks the UPF attaches to; fields are `iface`, `vlan`, `subnet`, `gateway`, `attach`, `resource_name` and `ran_subnet`. All have defaults, so omitting this key gives the single-interface deployment on the default-route interface. See :doc:`Network Details </onramp/network>`.
   * - `core.networks.<name>.resource_name`
     - `intel.com/intel_sriov_vfio_access` (`access`), `intel.com/intel_sriov_vfio_core` (`core`)
     - SR-IOV resource pool name in `dpdk` mode.
   * - `core.upf.instances.<name>`
     - `default` (optional)
     - UPFs, each with `access` and `core` (`{network, ip}`), `ue_ip_pool`, `dnn` (the DNN that pool serves, defaulting to `internet`) and `mode`. `default` is the built-in UPF; every other instance is deployed by `5gc-upf-install`.
   * - `core.amf.ip`
     - `"10.76.28.113"`
     - IP address of AMF; edit to match IP address assigned to the server's network interface.
   * - `core.amf.external_traffic_policy`
     - unset
     - Optional `externalTrafficPolicy` of the AMF N2 Service; `Cluster` or `Local`.
   * - `core.ims.pcscf_ip`
     - unset (`"10.76.28.113"` in `main-ims.yml`)
     - Address of the node running the IMS P-CSCF and RTPengine; given to UEs by the SMF as their P-CSCF. Setting `core.ims` enables the IMS configuration of the Core values file.
   * - `core.ims.ue_ip_pool_ims`
     - unset (`192.168.200.0/24` in `main-ims.yml`)
     - UE address pool of the `ims` DNN, served by the built-in UPF.
   * - `core.upf.mode`
     - `af_packet`
     - UPF datapath mode for instances that do not set their own; set to `dpdk` to enable the integrated SR-IOV/DPDK rendering in the core and additional-UPF templates.
   * - `gnbsim.router.data_iface`
     - `ens18`
     - Network interface used by gNBsim; set to the server's interface (the Core derives its own interface from the default route).
   * - `oai.simulation`
     - `true`
     - Run UE in simulation mode; set to `false` to connect real UEs.
   * - `srsran.simulation`
     - `true`
     - Run UE in simulation mode; set to `false` to connect real UEs.
   * - `ocudu.simulation`
     - `true`
     - Run UE in simulation mode; set to `false` to deploy OCUDU without the simulated UE.
   * - `ocudu.docker.preflight.enabled`
     - `true`
     - Enable the OCUDU Docker CPU availability preflight check before gNB startup.
   * - `ocudu.docker.preflight.min_cpus`
     - `4`
     - Minimum CPU count that the Docker preflight must observe before the OCUDU gNB starts.
   * - `ocudu.docker.preflight.probe_image`
     - `ghcr.io/omec-project/pod-init:rel-1.3.2`
     - Helper image used by the OCUDU Docker preflight to probe CPU availability inside Docker.
   * - `ocudu.docker.preflight.purge_probe_image`
     - `true`
     - Remove the probe image on uninstall. Removal is skipped while any container still references the image, and in airgapped mode unless `airgapped.allow_purge` is set. Set to `false` when `probe_image` points at an image you manage yourself.
   * - `ocudu.servers[n].dpdk.enabled`
     - `false`
     - Enable per-node DPDK host preparation for OCUDU RU deployments.
   * - `ocudu.servers[n].dpdk.hugepages`
     - `2`
     - Number of 1 GB hugepages reserved on that OCUDU host before starting a DPDK gNB.
   * - `ocudu.servers[n].dpdk.pf_iface`
     - `enp81s0f3np3`
     - Fronthaul PF interface used to create VF 0 for that OCUDU node.
   * - `ocudu.servers[n].dpdk.du_mac_addr`
     - `00:33:22:33:00:11`
     - Optional VF 0 MAC override rendered into the DPDK gNB config.
   * - `ocudu.servers[n].dpdk.ru_mac_addr`
     - `70:b3:d5:e1:5e:7e`
     - RU fronthaul MAC address rendered into the DPDK gNB config.
   * - `ocudu.servers[n].dpdk.vf_bdf`
     - `"0000:51:19.0"`
     - Optional VF 0 PCI BDF override. The default is specific to one host; set it to the BDF of your VF 0, or to an empty string ("") to auto-discover it from sysfs.
   * - `ocudu.servers[n].dpdk.isolated_cpus`
     - `3-15`
     - CPUs isolated for the DPDK gNB process on that host, as a Linux CPU list (e.g. `3-15` or `28-33,84-89`). The OFH timing, OFH TX/RX and DU-high threads are pinned inside it; at least three CPUs are needed.
   * - `ocudu.servers[n].dpdk.cpu_pinning`
     - (derived)
     - Optional overrides for the gNB thread pinning: `ofh_timing_cpu` (one CPU), `ofh_txrx_cpu` and `du_high_cpus` (CPU lists). Each must lie inside `isolated_cpus` and no two may share a CPU; anything left out is derived from `isolated_cpus`.
   * - `n3iwf.servers[n].upf_next_hop`
     - unset (`core.amf.ip` is used)
     - Address of the Core server on the N3 network, used by that N3IWF server as next hop towards the UPF. Set it when N2 and N3 are separate networks.
   * - `n3iwue.servers[n].ue_ip`
     - unset (source address of the server's route to `n3iwf_ip`)
     - Address of that N3IWUE server on the network of the N3IWF's `n3iwf_ip`, used for IKE and IPsec.
   * - `n3iwue.servers[n].imsi`
     - `"001010100007500"`
     - IMSI of that UE; must be a subscriber of the Core, with a two-digit MNC.
   * - `n3iwue.servers[n].n3iwf_index`
     - `0`
     - Entry of `n3iwf.servers` that UE connects to.
   * - `n3iwue.ping_target`
     - unset (gateway of the UPF's core network)
     - Address pinged by `n3iwue-test`.
   * - `ims.helm.chart_version`
     - `0.0.7`
     - Version of the published `ims` chart (`oci://ghcr.io/opennetworkinglab/ims`); ignored when `ims.helm.local_charts` is `true`.
   * - `ims.mcc`, `ims.mnc`
     - `""`
     - PLMN of the IMS domain; empty takes the PLMN of the Core's network slices.
   * - `ims.host_node`
     - `""`
     - Node (`kubernetes.io/hostname`) that runs the P-CSCF and RTPengine on a multi-node cluster. A worker node needs a route to `core.ims.ue_ip_pool_ims` via the master node, which OnRamp does not add (this case has not been tested).
   * - `ims.dns.cluster_ip`
     - `""`
     - Fixed ClusterIP of the IMS DNS Service; empty keeps the previous one or picks a free address.
   * - `ims.provisioning.enabled`
     - `false` (`true` in `main-ims.yml`)
     - Provision subscribers in PyHSS after install; by default (`ims.provisioning.from_simapp: true`) they are taken from the Core's simapp configuration.
   * - `ims.security_context`
     - empty
     - `securityContext` of every IMS container (chart 0.0.5 or later). Empty sets `appArmorProfile: {type: Unconfined}` when a node that can run the IMS is Ubuntu 26.04 or later (MySQL otherwise crash loops there); `{}` keeps the node's AppArmor profile; any other value is used as given.
   * - `ims.values`
     - `{}`
     - Additional Helm values of the `ims` chart, merged over those set by the blueprint.
   * - `airgapped.enabled`
     - `false`
     - Skip gated `apt update` cache refreshes for offline or mirror-backed deployments. Also makes the 5gc role install the MongoDB and Strimzi operators and the local-path-provisioner from local charts and manifests (see the `core.*.operator.*` rows below).
   * - `airgapped.allow_purge`
     - `false`
     - Permit playbooks to remove conflicting packages even in airgapped mode when a role supports that behavior. Also lets gNB and N3IWF uninstall remove the Docker CPU preflight probe image, which is otherwise kept for the next offline preflight.
   * - `*.helm.local_charts`
     - `false`
     - Loads Helm Charts from public repo; set to `true` to utilize
       local charts, with `*.helm.charts_ref` set to local path name.
   * - `core.mongodb.members`
     - chart default
     - Number of MongoDB replica set members; set to `1` to shrink the footprint.
   * - `core.mongodb.arbiters`
     - chart default
     - Number of MongoDB arbiters; set to `0` for a single-member deployment.
   * - `core.mongodb.resources`
     - chart default
     - CPU/memory `requests` and `limits` for the `mongod` and `agent` containers.
   * - `core.mongodb.operator.helm.chart_version`
     - `""` (latest)
     - Version of the MongoDB Controllers for Kubernetes operator chart.
   * - `core.mongodb.operator.helm.local_chart`
     - `/var/lib/aether-ops/helm-charts/mongodb-kubernetes/helm_chart`
     - Airgapped mode only: directory of a local MongoDB operator chart, installed instead of the online one. The default path is used automatically when it exists; a path set explicitly must exist, or the install fails.
   * - `core.mongodb.operator.lpp.version`
     - `v0.0.24`
     - local-path-provisioner version installed when the cluster has no default StorageClass.
   * - `core.mongodb.operator.lpp.local_manifest`
     - `/var/lib/aether-ops/local-path-storage.yaml`
     - Airgapped mode only: local local-path-provisioner manifest, used for both install and uninstall; the install fails if it is needed and missing.
   * - `core.kafka.operator.helm.chart_version`
     - `0.49.1`
     - Version of the Strimzi Kafka operator chart.
   * - `core.kafka.operator.helm.local_chart`
     - `/var/lib/aether-ops/helm-charts/strimzi-kafka-operator/helm-charts/helm3/strimzi-kafka-operator`
     - Airgapped mode only: directory of a local Strimzi operator chart, installed instead of the online one. The default path is used automatically when it exists; a path set explicitly must exist, or the install fails.
   * - `proxy.enabled`
     - `false`
     - Enable HTTP proxy support for all deployment steps; set to `true`
       when deploying behind a corporate or institutional proxy.
   * - `proxy.http_proxy`
     - `""`
     - HTTP proxy URL (e.g., ``http://proxy.example.com:3128``).
   * - `proxy.https_proxy`
     - `""`
     - HTTPS proxy URL (e.g., ``http://proxy.example.com:3128``).
   * - `proxy.no_proxy`
     - See ``vars/main.yml``
     - Comma-separated list of hosts and CIDRs that bypass the proxy;
       the default includes localhost, private subnets, and Kubernetes
       internal domains as defined in ``vars/main.yml``.

In addition to the variables listed in the preceding table, the vars
file also references other configuration files required by each
component. These include values override files used by Helm,
along with other ad hoc files directly processed by the component.
Note that alternative config files used by other blueprints are often
available in the same directory. Edit these variable settings to
substitute custom config files.

.. list-table::
   :widths: 25 50
   :header-rows: 1

   * - Variable
     - Default Path Name
   * - `amp.monitor_dashboard`
     - `deps/amp/roles/monitor-load/templates/5g-monitoring/`
   * - `core.values_file`
     - `deps/5gc/roles/core/templates/sdcore-5g-values.yaml`
   * - `gnbsim.servers`
     - `deps/gnbsim/config/gnbsim-default.yaml` and similar per-container config files
   * - `k8s.rke2.config.params_file.master`
     - `deps/k8s/roles/rke2/templates/master-config.yaml`
   * - `k8s.rke2.config.params_file.worker`
     - `deps/k8s/roles/rke2/templates/worker-config.yaml`
   * - `oai.servers[0].gnb_conf`
     - `deps/oai/roles/gNb/templates/gnb.sa.band78.fr1.106PRB.usrpb210.conf`
   * - `oai.servers[0].ue_conf`
     - `deps/oai/roles/uEsimulator/templates/ue.conf`
   * - `srsran.servers[0].gnb_conf`
     - `deps/srsran/roles/gNB/templates/gnb_zmq.yaml`
   * - `srsran.servers[0].ue_conf`
     - `deps/srsran/roles/uEsimulator/templates/ue_zmq.conf`
   * - `ocudu.servers[0].gnb_conf`
     - `deps/ocudu/roles/gNB/templates/gnb_zmq.yaml`
   * - `ocudu.servers[0].ue_conf`
     - `deps/ocudu/roles/uEsimulator/templates/ue_zmq.conf`
   * - `ocudu.servers[0].dpdk.*`
     - `deps/ocudu/roles/gNB/templates/gnb_dpdk_benetel.yaml`, plus DPDK host settings and RU companion config fragments under `deps/ocudu/roles/dpdk/templates/`
   * - `n3iwf.servers[0].conf_file`
     - `deps/n3iwf/roles/n3iwf/templates/n3iwf-default.yaml`
   * - `n3iwue.servers[0].conf_file`
     - `deps/n3iwf/roles/n3iwue/templates/n3iwue-default.yaml`
   * - `ims.*` (all settings)
     - `deps/ims/vars/main.yml`
   * - `ueransim.servers`
     - `deps/ueransim/config/custom-gnb.yaml`
   * -
     - `deps/ueransim/config/custom-ue.yaml`
