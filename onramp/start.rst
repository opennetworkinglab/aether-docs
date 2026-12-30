Quick Start
-----------------------

This section describes a low-overhead way to get started with OnRamp.
It brings up a one-node Kubernetes cluster, deploys a 5G version of
SD-Core on that cluster, and runs an emulated 5G workload against the
5G Core. It assumes a modest server that meets the following
requirements:

* x86-64 CPU with AVX2 support (Intel Haswell or newer),
  with at least 4 CPU cores (ideally 8) and 16GB RAM (ideally 32GB).
  The UPF image is built for Haswell (``-march=haswell``) and fails with
  an "illegal instruction" error on older CPUs.
* Clean install of Ubuntu Server 22.04, 24.04 or 26.04, with the stock
  Ubuntu kernel.

For example, something like an Intel NUC is likely more than enough to get
started.

While it's possible to use OnRamp to deploy Aether on a laptop (e.g.,
in a VirtualBox VM), because the goal is to eventually scale a
deployment and/or run Aether 24/7, OnRamp has been developed and
tested on physical servers and server-based VMs. The latter includes
Proxmox (see the example configuration shown in :numref:`Figure %s
<fig-proxmox>`); AWS (specify an ``m7i-flex.2xlarge`` instance); and CloudLab
(specify either a ``small-lan`` or ``single-pc-ubuntu`` instance).

.. _fig-proxmox:
.. figure:: figures/proxmox.png
    :width: 500px
    :align: center

    Example configuration of Proxmox VM.


Prep Environment
~~~~~~~~~~~~~~~~~~~~~

To install Aether OnRamp, the Ansible user must be able to run
``sudo``. Allowing ``sudo`` without a password is simplest; otherwise, set
``ansible_sudo_pass`` for each node in ``hosts.ini`` (the commented
examples in that file show how). There should also be no firewall
running on the server. You can verify this is the case by executing
the following, which should report ``Status: inactive``:

.. code-block::

   $ sudo ufw status
   Status: inactive

Your server should use *systemd-networkd* to configure the network,
which you can verify by typing:

.. code-block::

   $ systemctl status systemd-networkd.service

Note that Aether assumes Ubuntu Server (as opposed to Ubuntu Desktop),
the main implication being that it uses *systemd-networkd* rather than
*Network Manager* to manage network settings. When an interface that
carries a UPF network is managed by *systemd-networkd*, the SD-Core
install declares the UPF's macvlan interfaces to *systemd-networkd* in
drop-in configuration files, so they persist across reboots and network restarts. When
it is not, the install falls back to creating those macvlan interfaces
directly (through the ``aether-5gc-macvlan`` service) and prints a
message saying so. This alternative works, but *systemd-networkd* is the
tested configuration.

OnRamp depends on Ansible (ansible-core 2.16 or newer) and a few other
host-side tools. ``sshpass`` is needed only when Ansible logs in with
an ``ansible_password`` set in ``hosts.ini``, and is not used with
SSH key-based login; ``git`` and ``make`` are often already installed
on Ubuntu Server. Installing all four does no harm. On Ubuntu 24.04 and 26.04, install the required packages as
follows:

.. code-block::

   $ sudo apt update
   $ sudo apt install sshpass ansible make git

On Ubuntu 22.04, the ``ansible`` package in the Ubuntu archive
(ansible-core 2.10) is too old, so install Ansible from the Ansible
PPA instead:

.. code-block::

   $ sudo add-apt-repository --yes --update ppa:ansible/ansible
   $ sudo apt install sshpass ansible make git

The Ansible collections OnRamp needs are installed later, once you
have cloned the OnRamp repository (see `Download Aether OnRamp`_).

If you are deploying in an offline environment or from a local mirror
that should not refresh upstream package indexes, set
``airgapped.enabled: true`` in ``vars/main.yml`` before running the
install targets. This tells OnRamp to skip the gated ``apt`` cache
refreshes that would otherwise fail on disconnected hosts. In that
mode, you are responsible for ensuring the required packages are
already present or available from your local mirror. In airgapped
mode, ``aether-5gc-install`` installs the MongoDB and Strimzi operators
from local Helm charts rather than from their online repositories. It
looks for them where the ``aether-ops`` bootstrap bundle stages them
(``/var/lib/aether-ops/helm-charts/mongodb-kubernetes/helm_chart`` and
``/var/lib/aether-ops/helm-charts/strimzi-kafka-operator/helm-charts/helm3/strimzi-kafka-operator``),
or at the paths set in ``core.mongodb.operator.helm.local_chart`` and
``core.kafka.operator.helm.local_chart``. A path set in one of these
variables must exist, or the operator install fails. When the variable
is not set and no chart is found at the default path, that operator is
skipped, and the SD-Core install fails unless the operator and its
CRDs are already present in the cluster. Likewise, when the
cluster has no default StorageClass, the local-path-provisioner is
installed from a local manifest
(``/var/lib/aether-ops/local-path-storage.yaml``, or
``core.mongodb.operator.lpp.local_manifest``), and the install fails if
that file is missing.

Once installed, displaying the Ansible version number should result in
output similar to the following on Ubuntu 26.04. The exact patch
version and Python build details may vary by package update, and
Ubuntu 22.04 and 24.04 ship older Ansible versions, so the output
on those releases will differ.

.. code-block::

   $ ansible --version
   ansible [core 2.20.1]
     config file = None
     configured module search path = ['~/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
     ansible python module location = /usr/lib/python3/dist-packages/ansible
     ansible collection location = ~/.ansible/collections:/usr/share/ansible/collections
     executable location = /usr/bin/ansible
     python version = 3.14.4 (main, Aug 20 2026, 10:41:58) [GCC 15.2.0] (/usr/bin/python3)
     jinja version = 3.1.6
     pyyaml version = 6.0.3 (with libyaml v0.2.5)


Download Aether OnRamp
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Once ready, clone the Aether OnRamp repo on this target deployment
server:

.. code-block::

   $ git clone https://github.com/opennetworkinglab/aether-onramp.git
   $ cd aether-onramp

OnRamp's playbooks also use a few Ansible collections (such as
``community.docker`` and ``ansible.utils``), pinned in
``requirements.yml``. Install them from the ``aether-onramp``
directory:

.. code-block::

   $ ansible-galaxy collection install -r requirements.yml

If that command fails because the Ansible Galaxy server is unavailable,
install the same versions from GitHub instead (this requires ``git``):

.. code-block::

   $ ansible-galaxy collection install -r requirements-github.yml

Taking a quick look at your ``aether-onramp`` directory, there are
four things to note:

1. The ``deps`` directory contains the Ansible deployment
   specifications for all the Aether subsystems. Each of these
   subdirectories (e.g., ``deps/5gc``) is self-contained, meaning you
   can execute the Make targets in each individual directory. These
   component directories are included directly in the ``aether-onramp``
   repository checkout. Doing so causes Ansible to run the
   corresponding playbook. For example, the installation playbook for
   the 5G Core can be found in
   ``deps/5gc/roles/core/tasks/install.yml``.

2. The Makefile in the main OnRamp directory imports (``#include``)
   the per-subsystem Makefiles, meaning all the individual steps
   required to install Aether can be managed from this main directory.
   The Makefile includes comments listing the key Make targets defined
   by the included Makefiles. *Importantly, the rest of this guide
   assumes you are working in the main OnRamp directory, and not in
   the individual subsystems.*

3. File ``vars/main.yml`` defines all the Ansible variables you will
   potentially need to modify to specify your deployment scenario.
   This file is the union of all the per-component ``vars/main.yml``
   files you find in the corresponding ``deps`` directory. This
   top-level variable file overrides the per-component var files, so
   you will not need to modify the latter. Note that the ``vars``
   directory contains several variants of ``main.yml``, where we think
   of each as specifying a *blueprint* for a different configuration
   of Aether. The default ``main.yml`` (which is equivalent to
   ``main-quickstart.yml``, except with non-default settings commented
   out) gives the blueprint for the Quick Start deployment described
   in this section. We'll substitute the other blueprints in later
   sections.

4. File ``hosts.ini`` (host inventory) is Ansible's way of specifying
   the set of servers (physical or virtual) that Ansible targets with
   various installation playbooks. The default version of ``hosts.ini``
   included with OnRamp is simplified to run everything on a single
   server (the one you've cloned the repo onto), with additional lines
   you may eventually need for a multi-node cluster commented out. In
   the shipped single-node example, Ansible refers to that server as
   ``node1``; the checked-in default inventory currently maps ``node1``
   to ``127.0.0.1`` as a placeholder for local single-node execution.
   For an actual deployment, replace the loopback address and
   credentials with the values for your target server. The GitHub
   Actions workflows in the ``aether-onramp`` repository under
   ``.github/workflows`` generate their own ``hosts.ini`` and, for
   single-node tests, use ``localhost ansible_connection=local``
   instead of this checked-in ``node1`` example.

Set Target Parameters
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Quick Start deployment described in this section requires that you
modify two sets of parameters to reflect the specifics of your target
deployment.

The first set is in file ``hosts.ini``, where you will need to give the IP
address and login credentials for the server you are working on. At
this stage, we assume the server you downloaded OnRamp onto is the
same server you will be installing Aether on. If your checkout still
shows ``node1 ansible_host=127.0.0.1 ...``, that is only the local
placeholder; change it to the server's reachable management address
before running the playbooks remotely. The checked-in example keeps the
active inventory entry minimal and shows password-based access only as
an optional commented example.

.. code-block::

   # Optional for password-based access:
   # node1  ansible_host=10.76.28.113 ansible_user=<username> ansible_password=<password> ansible_sudo_pass=<sudo-password>
   node1  ansible_host=10.76.28.113 ansible_user=aether

In this example, address ``10.76.28.113`` and the username ``aether``
need to be replaced with the appropriate values. If you use password
authentication instead of SSH keys, uncomment the optional example and
replace the placeholder values there as well.

Note that if you set up your server to use SSH keys instead
of passwords, update the ``hosts.ini`` with your private key (accordingly
adjust the location and filename of your private key)

.. code-block::

   node1  ansible_host=10.76.28.113 ansible_user=aether ansible_ssh_private_key_file=~/.ssh/id_rsa


The second set of parameters is in ``vars/main.yml``, where the line
(in the ``gnbsim`` section) currently reading

.. code-block::

   data_iface: ens18

needs to be edited to replace ``ens18`` with the device interface for
your server. (The Core finds its own interface from the server's
default route, so there is no corresponding line in the ``core``
section.) The line specifying the IP address of the Core's AMF
needs to be edited to reflect your server's IP address:

.. code-block::

   amf:
      ip: "10.76.28.113"

You can learn your server's IP address and interface using the Linux ``ip``
command:

.. code-block::

   $ ip a
   1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
       link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
       inet 127.0.0.1/8 scope host lo
          valid_lft forever preferred_lft forever
       inet6 ::1/128 scope host
          valid_lft forever preferred_lft forever
   2: ens18: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
       link/ether 2c:f0:5d:f2:d8:21 brd ff:ff:ff:ff:ff:ff
       inet 10.76.28.113/24 metric 100 brd 10.76.28.255 scope global ens3
          valid_lft forever preferred_lft forever
       inet6 fe80::2ef0:5dff:fef2:d821/64 scope link
          valid_lft forever preferred_lft forever

In this example, the reported interface is ``ens18`` and the IP
address is ``10.76.28.113`` on subnet ``10.76.28.0/24``.  We will use
these three values as a running example throughout the guide, as a
placeholder for your local details.

Note that ``vars/main.yml`` and ``hosts.ini`` are the only two files
you need to modify for now, but there are additional config files that
you may want to modify as we move beyond the Quick Start deployment.
We'll identify those files throughout this section, for informational
purposes, and revisit them in later sections.

At this point, the only verification step you can take is to type the following:

.. code-block::

   $ make aether-pingall

The output should show that Ansible is able to securely connect to all
the nodes in your deployment, which is currently just the one that
Ansible knows as ``node1``.

Configure Proxy (Optional)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If your server accesses the Internet through an HTTP proxy, enable
proxy support by editing the ``proxy`` section in
``vars/main.yml``:

.. code-block:: yaml

   proxy:
     enabled: true
     http_proxy: "http://proxy.example.com:3128"
     https_proxy: "http://proxy.example.com:3128"
     no_proxy: "localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,10.42.0.0/16,10.43.0.0/16,.svc,.svc.cluster.local,.cluster.local"

When ``proxy.enabled`` is ``true``, OnRamp automatically propagates
proxy settings to all deployment steps. This includes Ansible tasks
that download software (e.g., ``apt``, ``pip``, ``helm``), the Docker
daemon on nodes running Docker-based components, and RKE2's embedded
containerd runtime on Kubernetes nodes. Adjust ``no_proxy`` to include
any additional internal hosts or domains that should bypass the proxy.

When ``proxy.enabled`` is ``false`` (the default), the proxy section
has no effect and can be left as-is.

Install Kubernetes
~~~~~~~~~~~~~~~~~~~

The next step is to bring up an RKE2.0 Kubernetes cluster on your
target server. Do this by typing:

.. code-block::

   $ make aether-k8s-install

Note that the Ansible playbooks triggered by this (and other) make
targets will output red results from time-to-time (indicating an
exception or failure), but as long as Ansible keeps progressing
through the playbook, such output can be safely ignored.

Many of the tasks specified in the various Ansible playbooks result in
calls to Kubernetes, either directly via ``kubectl``, or indirectly
via ``helm``. This means that you may want to run some combination of the
following commands to verify that the right things happened:

.. code-block::

   $ kubectl get pods --all-namespaces
   $ helm repo list
   $ helm list --namespace kube-system

The first reports the set of Kubernetes namespaces currently running;
the second shows the known set of repos you are pulling charts from;
and the third shows the version numbers of the charts currently
deployed in the ``kube-system`` namespace.

If you are not familiar with ``kubectl`` (the CLI for Kubernetes), we
recommend that you start with `Kubernetes Tutorial
<https://kubernetes.io/docs/tutorials/kubernetes-basics/>`__.

Once the playbook completes, executing ``kubectl`` will show the
``kube-system`` namespace running, with output looking something like
the following:

.. code-block::

   $ kubectl get pods --all-namespaces
   NAMESPACE            NAME                                                   READY   STATUS      RESTARTS       AGE
   kube-system          cloud-controller-manager-node1                         1/1     Running     0              4d6h
   kube-system          etcd-node1                                             1/1     Running     0              4d6h
   kube-system          helm-install-rke2-canal-tswmm                          0/1     Completed   0              4d6h
   kube-system          helm-install-rke2-coredns-qksdc                        0/1     Completed   0              4d6h
   kube-system          helm-install-rke2-metrics-server-vlvth                 0/1     Completed   0              4d6h
   kube-system          helm-install-rke2-multus-htszr                         0/1     Completed   0              4d6h
   kube-system          helm-install-rke2-runtimeclasses-mqg2c                 0/1     Completed   0              4d6h
   kube-system          helm-install-rke2-snapshot-controller-crd-9xftw        0/1     Completed   0              4d6h
   kube-system          helm-install-rke2-snapshot-controller-dxn6s            0/1     Completed   1 (4d6h ago)   4d6h
   kube-system          helm-install-rke2-traefik-crd-4nljp                    0/1     Completed   0              4d6h
   kube-system          helm-install-rke2-traefik-t6q65                        0/1     Completed   2 (4d6h ago)   4d6h
   kube-system          kube-apiserver-node1                                   1/1     Running     0              4d6h
   kube-system          kube-controller-manager-node1                          1/1     Running     0              4d6h
   kube-system          kube-proxy-node1                                       1/1     Running     0              4d6h
   kube-system          kube-scheduler-node1                                   1/1     Running     0              4d6h
   kube-system          rke2-canal-nkcv7                                       2/2     Running     0              4d6h
   kube-system          rke2-coredns-rke2-coredns-6b85489767-v8jfs             1/1     Running     0              4d6h
   kube-system          rke2-coredns-rke2-coredns-autoscaler-8fcd75dfd-tzltc   1/1     Running     0              4d6h
   kube-system          rke2-metrics-server-9d9d8b8f-vg7lw                     1/1     Running     0              4d6h
   kube-system          rke2-multus-x6xk4                                      1/1     Running     0              4d6h
   kube-system          rke2-snapshot-controller-5d85999559-kc4ld              1/1     Running     0              4d6h
   kube-system          rke2-traefik-4td4d                                     1/1     Running     0              4d6h

If you are interested in seeing the details about how Kubernetes is
customized for Aether, look at
``deps/k8s/roles/rke2/templates/master-config.yaml``.  Of particular
note, we have instructed Kubernetes to allow service for ports ranging
from ``2000`` to ``36767`` and we are using the ``multus`` and
``canal`` CNI plugins.

Install SD-Core
~~~~~~~~~~~~~~~~~~~~~~~~~

We are now ready to bring up the 5G version of the SD-Core. To do
that, type:

.. code-block::

   $ make aether-5gc-install

Besides SD-Core itself, this target installs the supporting software
that SD-Core's MongoDB and Kafka databases depend on. MongoDB and Kafka
are run by their Kubernetes operators (the MongoDB Controllers for
Kubernetes operator and the Strimzi Kafka operator), which OnRamp
installs into the ``aether-5gc`` namespace via ``helm`` before it
installs the SD-Core chart. Because each MongoDB member needs a
PersistentVolume, OnRamp also installs Rancher's local-path-provisioner
and makes it the default StorageClass, unless the cluster already has a
default StorageClass.

``kubectl`` will now show the ``aether-5gc`` namespace running (in addition
to ``kube-system``), with output similar to the following. In addition
to the SD-Core pods shown here, expect pods for the MongoDB and Strimzi
operators and for the MongoDB and Kafka instances they manage. The
output below omits them, and their exact names depend on the operator
versions installed.

.. code-block::

   $ kubectl get pods -n aether-5gc
   NAME                                           READY   STATUS    RESTARTS   AGE
   af-794f6bc999-8z9td                            1/1     Running   0          7h43m
   amf-5d84ccb587-x8b2r                           1/1     Running   0          7h43m
   ausf-57c665bd98-r9t9x                          1/1     Running   0          7h43m
   kafka-dual-0                                   1/1     Running   0          7h43m
   kafka-entity-operator-76764c7dfc-mptj8         2/2     Running   0          7h43m
   metricfunc-6bdb886f6d-jmn8s                    1/1     Running   0          7h43m
   mongodb-0                                      2/2     Running   0          7h43m
   mongodb-1                                      2/2     Running   0          7h43m
   mongodb-arb-0                                  2/2     Running   0          7h43m
   mongodb-kubernetes-operator-7989c65684-bvlxw   1/1     Running   0          7h44m
   nrf-5b76f8cbdc-fb8ws                           1/1     Running   0          7h43m
   nssf-749598c758-lwkzm                          1/1     Running   0          7h43m
   pcf-6c77f966d5-j86p9                           1/1     Running   0          7h43m
   simapp-6549f79d79-rh6dq                        1/1     Running   0          7h43m
   smf-5f7bcc456b-95567                           1/1     Running   0          7h43m
   strimzi-cluster-operator-7c667c9ccb-7xtcn      1/1     Running   0          7h44m
   udm-5bc879dc6c-4dqhf                           1/1     Running   0          7h43m
   udr-59f87695b4-sbs4s                           1/1     Running   0          7h43m
   upf-0                                          5/5     Running   0          7h43m
   webui-76c549747b-6xv2r                         1/1     Running   0          7h43m

If you see problematic pods that are not getting into the ``Running``
state, a reset usually corrects the problem. Type:

.. code-block::

   make aether-5gc-reset

Once running, you will recognize pods that correspond to many of the
microservices discussed is `Chapter 5
<https://5g.systemsapproach.org/core.html>`__. For example,
``amf-5887bbf6c5-pc9g2`` implements the AMF.

.. admonition:: Troubleshooting Hint

  If you see failures of the ``find ens18's netplan network
  directory`` task in the ``router`` role, it indicates that
  *systemd-networkd* is not configured as expected. Check the OnRamp
  `Troubleshooting Wiki Page
  <https://wiki.aetherproject.org/display/HOME/Troubleshooting>`__
  for possible workarounds.

If you are interested in seeing the details about how SD-Core is
configured, look at
``deps/5gc/roles/core/templates/sdcore-5g-values.yaml``.  This is an
example of a *values override* file that Helm passes along to
Kubernetes when launching the service. Most of the default settings
will remain unchanged, with the main exception being the
``subscribers`` block of the ``omec-sub-provision`` section. This
block will eventually need to be edited to reflect the SIM cards you
actually deploy. We return to this topic in the section describing how
to bring up a physical gNB.


Run Emulated RAN Test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

We can now test SD-Core with emulated traffic by typing:

.. code-block::

   $ make aether-gnbsim-install
   $ make aether-gnbsim-run

Note that you can re-execute the ``aether-gnbsim-run`` target multiple
times, where the results of each run are saved in a file within the
Docker container running the test. You can access that file by typing:

.. code-block::

   $ docker exec -it gnbsim-1 cat summary.log

If ``aether-gnbsim-install`` had to provision Docker on the host, your
current shell may not yet see the new ``docker`` group membership. Log
out and back in again, or run ``newgrp docker``, before retrying the
command.

If successful, the output should look like the following:

.. code-block::

   2023-08-09T19:57:09Z [INFO][GNBSIM][Summary] Profile Name: profile2 , Profile Type: pdusessest
   2023-08-09T19:57:09Z [INFO][GNBSIM][Summary] UEs Passed: 5 , UEs Failed: 0
   2023-08-09T19:57:09Z [INFO][GNBSIM][Summary] Profile Status: PASS

This particular test, which runs the cryptically named ``pdusessest``
profile, emulates five UEs, each of which: (1) registers with the
Core, (2) initiates a user plane session, and (3) sends a minimal data
packet over that session. In addition to displaying the summary
results, you can also open a shell in the ``gnbsim-1`` container,
where you can view the full trace of every run of the emulation, each
of which has been saved in a timestamped file:

.. code-block::

   $ docker exec -it gnbsim-1 bash
   bash-5.1# ls
   gnbsim                          gnbsim1-20230809T125702.config  summary.log
   gnbsim.log                      gnbsim1-20230809T125702.log
   bash-5.1# more gnbsim1-20230809T125702.log
   2023-08-09T19:57:05Z [INFO][GNBSIM][App] App Name: GNBSIM
   2023-08-09T19:57:05Z [INFO][GNBSIM][App] Setting log level to: info
   2023-08-09T19:57:05Z [INFO][GNBSIM][GNodeB][gnb1] GNodeB IP: 172.20.0.2 GNodeB Port: 9487
   2023-08-09T19:57:05Z [INFO][GNBSIM][GNodeB][UserPlaneTransport] User Plane transport listening on: 172.20.0.2:2152
   2023-08-09T19:57:05Z [INFO][GNBSIM][GNodeB] Current range selector value: 63
   2023-08-09T19:57:05Z [INFO][GNBSIM][GNodeB] Current ID range start: 1056964608 end: 1073741823
   2023-08-09T19:57:05Z [INFO][GNBSIM][GNodeB][ControlPlaneTransport] Connected to AMF, AMF IP: 10.76.28.113 AMF Port: 38412
   ...

.. admonition:: Troubleshooting Hint

  If ``summary.log`` is empty, it means the emulation did not run due
  to a configuration error. To debug the problem, open a bash shell on
  the gNBsim container (as shown in the preceding example), and look
  at ``gnbsim.log``.

.. admonition:: Troubleshooting Hint

  If ``summary.log`` reports ``UEs Passed: 0 , UEs Failed: 5`` then it
  may be the case that SD-Core did not come up cleanly. Type
  ``make aether-5gc-reset``, and after verifying all pods are running
  with ``kubectl``, run gNBsim again.

  Another possibility is that you have multiple SD-Cores running in
  the same broadcast domain. This causes ARP to behave in unexpected
  ways, which interferes with OnRamp's ability to establish a route
  to the UPF pod.

If you are interested in the config file that controls the test,
including the option of enabling other profiles, take a look at
``deps/gnbsim/config/gnbsim-default.yaml``. We return to the issue of
customizing gNBsim in a later section, but for now there are some
simple modifications you can try. For example, the following code
block defines a set of parameters for ``pdusessest`` (also known as
``profile2``):

.. code-block::

    - profileType: pdusessest         # UE Initiated Session
      profileName: profile2
      enable: true
      gnbName: gnb1
      execInParallel: false
      startImsi: "001010100007510"
      ueCount: 5
      defaultAs: "{{ ping_target }}"
      perUserTimeout: 100
      plmnId:
        mcc: "001"
        mnc: "01"
      dnn: "internet"
      sNssai:
        sst: 1
        sd: "010203"
      dataPktCount: 5
      opc: "981d464c7c52eb6e5036234984ad0bcf"
      key: "5122250214c33e723a5dd523fc145fc0"
      sequenceNumber: "16f3b3f70fc2"

You can edit ``ueCount`` to change the number of UEs included in the
emulation (currently limited to 100) and you can set
``execInParallel`` to ``true`` to emulate those UEs connecting to the
Core in parallel (rather than serially). You can also change variable
``defaultAs: "{{ ping_target }}"`` to specify the target of ICMP Echo
Request packets sent by the emulated UEs. Selecting the IP address of
a real-world server (e.g., ``8.8.8.8``) is a good test of end-to-end
connectivity. Finally, you can change the amount of information gNBsim
outputs by modifying ``logLevel`` in the ``logger`` block at the end
of the file.  For any changes you make, just rerun ``make
aether-gnbsim-run`` to see the effects; you do not need to reinstall
gNBsim.

Clean Up
~~~~~~~~~~~~~~~~~

We recommend continuing on to the next section before wrapping up, but
when you are ready to tear down your Quick Start deployment of Aether,
simply execute the following commands:

.. code-block::

   $ make aether-gnbsim-uninstall
   $ make aether-5gc-uninstall
   $ make aether-k8s-uninstall

The ``aether-5gc-uninstall`` target also removes the MongoDB and
Strimzi operators, the Strimzi CRDs, and the local-path-provisioner
(the latter only if no other PersistentVolumeClaim in the cluster still
uses the ``local-path`` StorageClass).

Note that while we stepped through the system one component at a time,
OnRamp includes compound Make targets. For example, you can uninstall
everything covered in this section by typing:

.. code-block::

   $ make aether-uninstall

Look at the ``Makefile`` to see the available set of Make targets.
