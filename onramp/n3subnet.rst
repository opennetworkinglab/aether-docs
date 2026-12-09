Override Default N3 Subnet
-----------------------------

By default, OnRamp manages an isolated subnet (``192.168.252.0/24``)
for the N3 interface. This prevents attaching gNBs on multiple subnets
and/or on subnets that are multiple hops away. This section describes
how to override this setting. It is not technically a self-contained
blueprint, but rather, a configuration option that can be applied to
any of the Aether blueprints.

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
