Development Support
-----------------------

OnRamp's primary goal is to support users that want to deploy
officially released versions of Aether on local hardware, but it also
provides a way for users that want to develop new features to deploy
and test them. To this end, this section describes how to configure
OnRamp to use locally modified components, such as Helm Charts and
Docker images (including new images built from source code).

At a low level, development is a component-specific task, and users
are referred to documentation for the respective subsystems:

* To develop SD-Core, see the :doc:`SD-Core Guide <sdcore:index>`.

* To develop SD-RAN, see the :doc:`SD-RAN Guide <sdran:index>`.

* ROC is being archived; see :doc:`ROC Development </developer/roc>`
  for historical background on the runtime control API.

* To develop Monitoring Dashboards, see :doc:`Monitoring Development </developer/monitoring>`.

* To develop the RAN by modifying OCUDU source code, see
  :ref:`ocudu-development` below.

At a high level, OnRamp provides a means to deploy developmental
versions of Aether that include local modifications to the standard
components. These modifications range from coarse-grain (i.e.,
replacing the Helm Chart for an entire subsystem), to fine-grain
(i.e., replacing the container image for an individual microservice).
The following uses SD-Core as a specific example to illustrate how
this is done. The same approach can be applied to other subsystems.

Local Helm Charts
~~~~~~~~~~~~~~~~~~~~

To substitute a local Helm Chart—for example, one located in directory
``/home/ubuntu/aether/sdcore-helm-charts/sdcore-helm-charts`` on the
server where you run the OnRamp ``make`` targets—edit the ``helm``
block of the ``core`` section of ``vars/main.yml`` to replace:

.. code-block::

  helm:
    local_charts: false
    chart_ref: oci://ghcr.io/omec-project/sd-core
    chart_version: 6.2.2

with

.. code-block::

  helm:
    local_charts: true
    chart_ref: "/home/ubuntu/aether/sdcore-helm-charts/sdcore-helm-charts"
    chart_version: 6.2.2

Note that variable ``core.helm.local_charts`` is a boolean, and in
this example, the configured chart version stays ``chart_version: 6.2.2``.
When ``local_charts`` is set to ``true``, ``chart_version`` is ignored by
the playbook and the local chart contents are used directly.

Finally, while there are situations that require modifying full Helm
charts, it is also possibly to simply substitute an alternative values
override file for an existing chart by changing the
``core.values_file:`` variable in ``vars/main.yml``. This is a
standard practice when defining new blueprints, as discussed in
:doc:`Blueprint Overview </onramp/blueprints>`.


Local Container Images
~~~~~~~~~~~~~~~~~~~~~~~~~

Being able to modify a Helm Chart makes it possible to substitute
alternative container images for any or all the microservices
identified in the chart. But it is also possible to substitute just a
single container image while using the standard chart.

To substitute a locally built container image, edit the corresponding
block in the values override file that you have configured in
``vars/main.yml``; e.g.,
``deps/5gc/roles/core/templates/sdcore-5g-values.yaml``.  For example,
if you want to deploy the AMF image with tag ``my-amf:version-foo``
from the container registry of your personal GitLab account, then set
the ``images`` block of 5G control plane section accordingly:

.. code-block::

  5g-control-plane:
    enable5G: true
    images:
      repository: "registry.gitlab.com"
      tags:
        amf: my-account/my-amf:version-foo

A new Make target streamlines the process of frequently re-installing
the Kubernetes pods that implement the Core:

.. code-block::

  $ make 5gc-core-reset

If you are also modifying gNBsim in concert with changes to SD-Core,
then note that the former is not deployed on Kubernetes, and so there
is no Helm Chart or values override file. Instead, you simply need to
modify the ``image`` variable in the ``gnbsim`` section of
``vars/main.yml`` to reference your locally built image:

.. code-block::

  gnbsim:
    docker:
      container:
        image: omecproject/5gc-gnbsim:main-PR_88-cc0d21b

For convenience, the following Make target restarts the container,
which pulls in the new image.

.. code-block::

  $ make gnbsim-reset

Keep in mind that you can also rerun gNBsim with the *same* container,
but loading the latest gNBsim config file, by typing:

.. code-block::

  $ make aether-gnbsim-run

Because resetting a component and then rerunning gNBsim is such a
common sequence, OnRamp also defines Make targets that combine these
steps. Which one to use depends on what you modified:

.. code-block::

  $ make 5g-core-test     # SD-Core: reset the Core, then run gNBsim
  $ make 5g-gnbsim-test   # gNBsim: reset its containers, then run it
  $ make 5g-test          # both: reset the Core and gNBsim, then run it

These targets assume that the Core and gNBsim have already been
installed (e.g., with ``make aether-5gc-install`` and
``make aether-gnbsim-install``).

.. _ocudu-development:

RAN Development with OCUDU
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The :doc:`OCUDU blueprint </onramp/ocudu>` runs the gNB as a Docker
container (not as a Kubernetes pod), using the image named by
variable ``ocudu.docker.container.gnb_image`` in ``vars/main.yml``.
Developing the RAN therefore comes down to three steps: (1) commit
your OCUDU source changes to a Git repository, (2) build a new OCUDU
image from that repository using the
`aether-docker-components <https://github.com/opennetworkinglab/aether-docker-components>`__
repository, and (3) point OnRamp at the new image and restart the
gNB. The rest of the Aether deployment (Kubernetes, SD-Core, and the
routes between the Core and the RAN) is left untouched, so the
modify-and-test loop only involves the OCUDU node(s).

The following assumes you have already brought up the OCUDU
blueprint with the published image, as described in :doc:`OCUDU
</onramp/ocudu>`, and verified that it works (e.g., using
``make ocudu-uesim-start`` in simulation mode). Starting from a known
working baseline makes it much easier to attribute any regression to
your code changes.

.. note::

   If you prefer to build OCUDU locally and run the ``gnb`` binary
   directly, without a container image, on a machine separate from
   the Aether Core, see :ref:`Running OCUDU as a Host Process on a
   Separate Machine <ocudu-host-process>`. That approach skips the
   image build and deploy steps below.

Step 1: Publish Your OCUDU Changes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``Dockerfile-ocudu`` does not copy source code from your local
workstation. Instead, it runs ``git clone --depth 1 --branch
${OCUDU_REF} ${OCUDU_REPO}``, where ``OCUDU_REPO`` defaults to the
upstream repository ``https://gitlab.com/ocudu/ocudu.git``. To build
your own code, fork
OCUDU (on GitLab, GitHub, or any Git server reachable from the build
host), create a branch off the OCUDU release you are targeting, and
push your changes to it:

.. code-block::

   $ git clone https://gitlab.com/ocudu/ocudu.git
   $ cd ocudu
   $ git checkout -b my-feature release_26_10
   # ... edit, build, and unit test the code locally ...
   $ git remote add fork https://gitlab.com/<your-account>/ocudu.git
   $ git push fork my-feature

Basing your branch on the same release that the Makefile in
aether-docker-components builds by default (variable ``OCUDU_REF``)
keeps the build dependencies and the gNB configuration templates
shipped with OnRamp in sync with your code.

Note that ``OCUDU_REF`` is passed to ``git clone --branch``, so it
must be a branch or tag name, not a commit SHA.

Step 2: Build a Custom OCUDU Image
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Clone aether-docker-components on a host with Docker installed. This
can be the OCUDU node itself, which avoids having to push the image to
a registry (see Step 3).

.. code-block::

   $ git clone https://github.com/opennetworkinglab/aether-docker-components.git
   $ cd aether-docker-components

Then build only the ``ocudu`` target, selecting your fork with
``OCUDU_REPO`` and your branch with ``OCUDU_REF``, and choosing an
image name and tag that cannot be confused with the published images:

.. code-block::

   $ make docker-build \
       DOCKER_TARGETS=ocudu \
       OCUDU_REPO=https://gitlab.com/<your-account>/ocudu.git \
       OCUDU_REF=my-feature \
       DOCKER_REPOSITORY=<your-account>/ \
       DOCKER_TAG=my-feature-v1

This produces image ``<your-account>/ocudu:my-feature-v1``. Note the
trailing ``/`` in ``DOCKER_REPOSITORY``; the Makefile concatenates
``DOCKER_REGISTRY``, ``DOCKER_REPOSITORY``, the target name, and
``DOCKER_TAG`` verbatim. The Makefile also records your repository,
your ref, and the commit that ref pointed to on the remote when
``make`` ran in the image's ``org.ocudu.upstream.source``,
``org.ocudu.upstream.ref``, and ``org.ocudu.upstream.commit`` labels:

.. code-block::

   $ docker inspect --format '{{ index .Config.Labels "org.ocudu.upstream.commit" }}' \
       <your-account>/ocudu:my-feature-v1

Treat these labels as metadata about the remote ref, not as proof of
the compiled revision. The Makefile looks up the commit with ``git
ls-remote``, separately from the ``git clone`` inside the build. If
Docker reused a cached clone layer (see the note below), the image
can carry the label of a newer commit than the code it contains. The
label only matches the compiled code when the clone step actually ran
(i.e., it is not marked ``CACHED`` in the build output).

Other build options are worth knowing about:

* ``OCUDU_MARCH`` (default ``x86-64-v2``) sets the target CPU
  architecture. Setting it to ``native`` produces faster code, but the
  image will then only run reliably on CPUs that match the build host.

* ``OCUDU_FORCE_MIN_POOL_WORKERS`` (default ``4``) patches
  ``apps/services/worker_manager/worker_manager.cpp`` with ``sed``
  before building. If your changes touch that file, either verify the
  patch still applies (the build log prints the matching line) or
  disable it by setting the variable to an empty string.

* ``DOCKER_BUILD_ARGS`` is passed directly to ``docker build``. For
  example, ``DOCKER_BUILD_ARGS="--build-arg NUM_JOBS=8"`` limits the
  number of parallel compile jobs on memory-constrained hosts.

.. note::

   Docker caches the layer that clones the OCUDU source. Because the
   ``git clone`` command line does not change when you push new
   commits to the same branch, a rebuild will silently reuse the old
   source. Either push each iteration to a new branch or tag (and set
   ``OCUDU_REF`` accordingly), or force the clone to run again with
   ``DOCKER_BUILD_ARGS="--no-cache"``. In both cases UHD, DPDK, and
   ROHC are rebuilt as well, since their build stages depend on the
   cloned source tree, so expect each iteration to take a while.

If you are also modifying the srsRAN UE simulator, the same Makefile
builds it from ``Dockerfile-ue`` (target ``ue``, upstream ref
``SRSRAN_UE_REF``), producing an image named ``srsran-ue``.

Step 3: Deploy the Custom Image with OnRamp
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

OnRamp starts the gNB on each server listed under ``[ocudu_nodes]`` in
``hosts.ini``, so the custom image must be available on those servers.
There are two ways to do this.

**Option A: Push the image to a registry.** This is the simplest
option when there are several OCUDU nodes, or when the image was
built on a different machine:

.. code-block::

   $ make docker-push DOCKER_TARGETS=ocudu \
       DOCKER_REPOSITORY=<your-account>/ DOCKER_TAG=my-feature-v1

**Option B: Build the image directly on the OCUDU node.** OnRamp
asks Docker to pull the image only if it is not already present, so a
locally built image is used as is, with no registry involved. Keep in
mind, however, that ``make ocudu-gnb-stop`` (and therefore
``make ocudu-gnb-uninstall``) *deletes* the image named by
``gnb_image`` at the time it runs, unless OnRamp is running in
airgapped mode. With this option, always stop the gNB **before**
building the new image and before pointing ``gnb_image`` at it;
otherwise the stop removes your new image and the next start tries
(and fails) to pull an image that only existed locally. Likewise,
``make ocudu-uesim-stop`` deletes the image named by ``ue_image``,
which matters if you also build a custom UE image locally.

Whichever option you use, deploy the new image from the OnRamp
directory in the following order. First, while ``vars/main.yml``
still references the image that is currently running, stop the UE
(in simulation mode) and the gNB:

.. code-block::

   $ make ocudu-uesim-stop
   $ make ocudu-gnb-stop

For Option B, build the new image on the OCUDU node now (Step 2).
Then edit ``vars/main.yml`` so that the ``ocudu`` section references
the new image:

.. code-block::

   ocudu:
     docker:
       container:
         gnb_image: <your-account>/ocudu:my-feature-v1
         ue_image: aetherproject/srsran-ue:rel-1.2.1

Finally, start the gNB (and, in simulation mode, the UE so that it
attaches to the new gNB):

.. code-block::

   $ make ocudu-gnb-start
   $ make ocudu-uesim-start

There is no need to reinstall Kubernetes, SD-Core, or the OCUDU
routes; ``ocudu-gnb-start`` only re-renders the gNB configuration and
recreates the ``ocudu-gnb`` container. As before, ``ocudu-uesim-start``
also runs a ping test through the Core, giving a quick end-to-end
check of your changes. For hardware-backed deployments, skip the
``uesim`` targets and test with your physical UEs instead.

Putting it together, a typical iteration looks like this:

.. code-block::

   # 1. On your development machine: commit and push the OCUDU change
   $ git commit -am "my change" && git push fork my-feature

   # 2. From the OnRamp directory, before touching vars/main.yml: stop the RAN
   $ make ocudu-uesim-stop
   $ make ocudu-gnb-stop

   # 3. Build (and, for Option A, push) the image from aether-docker-components
   $ make docker-build DOCKER_TARGETS=ocudu OCUDU_REF=my-feature \
       OCUDU_REPO=https://gitlab.com/<your-account>/ocudu.git \
       DOCKER_REPOSITORY=<your-account>/ DOCKER_TAG=my-feature-v2 \
       DOCKER_BUILD_ARGS="--no-cache"

   # 4. Update gnb_image in vars/main.yml to the new tag, then restart
   $ make ocudu-gnb-start
   $ make ocudu-uesim-start

Using a new tag on every iteration (``-v1``, ``-v2``, ...) makes it
obvious which build is running. With Option A, it also lets you roll
back by simply pointing ``gnb_image`` at an earlier tag, which
``ocudu-gnb-start`` pulls again from the registry. With Option B,
the stop in step 2 deletes the previous tag from the node, so to
roll back you have to rebuild that tag.

Debugging the Running gNB
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The gNB runs in a container named ``ocudu-gnb`` on each OCUDU node.
The following commands, run on that node, are useful while testing
changes:

.. code-block::

   $ docker logs -f ocudu-gnb                       # gNB console output
   $ docker exec -it ocudu-gnb bash                 # shell inside the container
   $ cat /var/lib/ocudu/conf/gnb_config.yaml        # rendered gNB configuration
   $ ls /var/lib/ocudu/pcap                         # pcaps (/var/log/ocudu in the container)

The rendered configuration is generated from the template selected by
``ocudu.servers[N].gnb_conf`` in ``vars/main.yml``. If your code
changes require new configuration parameters, add them to that
template in OnRamp's ``deps/ocudu/roles/gNB/templates`` directory
(or to a new template in that directory, with ``gnb_conf`` set to its
path relative to the OnRamp directory)
rather than editing the rendered file, which is overwritten on every
``ocudu-gnb-start``. By default the gNB logs to standard output, which
is what ``docker logs`` shows; to enable more verbose logging or
packet captures, adjust the ``log`` and ``pcap`` sections of the same
template. PCAP files are written to ``/var/lib/ocudu/pcap`` on the
host.

Directly Invoking Helm
~~~~~~~~~~~~~~~~~~~~~~~~~~

It is also possible to directly invoke Helm without engaging OnRamp's
Ansible playbooks. In this scenario, a developer might use OnRamp to
initially set up Aether (e.g., to deploy Kubernetes on a set of nodes,
install the routes and virtual bridges needed to interconnect the
components, and bring up an initial set of pods), but then iteratively
update the pods running on that cluster by executing ``helm``.  This
can be the basis for an efficient development loop for users with an
in-depth understanding of Helm and Kubernetes.

To see how this might work, it is helpful to look at an example
installation playbook, and see how key tasks map onto a corresponding
``helm`` commands. We'll use
``deps/5gc/roles/core/tasks/install.yml``, which installs the 5G core,
as an example. Consider the following block from the playbook
(simplified; it corresponds to a single Ansible task):

.. code-block::

  - name: deploy aether 5gc
    kubernetes.core.helm:
      name: sd-core
      release_namespace: aether-5gc
      create_namespace: true
      chart_ref: "{{ core.helm.chart_ref }}"
      chart_version: "{{ core.helm.chart_version }}"
      values_files:
        - /tmp/sdcore-5g-values.yaml
      wait: true
      wait_timeout: "5m0s"
      force: true
    when: inventory_hostname in groups['master_nodes']

Because ``core.helm.chart_ref`` points to an OCI registry
(``oci://ghcr.io/omec-project/sd-core`` by default), no Helm
repository needs to be added beforehand, and the task corresponds to
the following ``helm`` command:

.. code-block::

   $ helm upgrade --create-namespace \
                  --install \
                  --version $CHART_VERSION \
                  --wait \
                  --timeout 5m0s \
                  --namespace aether-5gc \
                  --values $VALUES_FILE \
                  sd-core \
                  oci://ghcr.io/omec-project/sd-core

The correspondence between task parameters and command arguments is
straightforward, keeping in mind that both approaches take advantage
of variables (as defined in ``vars/main.yml`` for the Ansible task,
and corresponding to shell variables ``CHART_VERSION`` and
``VALUES_FILE`` in our example command). The ``when`` line in the
task indicates that it is to be run on the ``master_nodes`` in your
``hosts.ini`` file; that node is where you would directly call
``helm``. Note that local charts can be used by
also executing the following command (reusing the example path name
from earlier in this section):

.. code-block::

   $ helm dep up /home/ubuntu/aether/sdcore-helm-charts/sdcore-helm-charts

You will see other tasks in the OnRamp playbooks. These tasks
primarily take care of bookkeeping; automating bookkeeping tasks
(including templating) is one of the main values that Ansible provides.

Finally, keep in mind that in using SD-Core to illustrate how to build
a customized modify-and-test loop, this section doesn't address some
of the peculiarities of the other components. For example, the
monitoring service allows you to program new features by loading
alternative "specifications" into the running pods (in addition to
installing new container images). This approach is described in the
:doc:`Monitoring Development </developer/monitoring>` section, and
implemented by the ``monitor-load`` role found in ``deps/amp/roles``.
