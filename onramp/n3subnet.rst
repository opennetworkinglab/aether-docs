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

To connect gNBs on more than one routed subnet, set ``ran_subnet`` to
a list. The UPF sends downlink GTP-U only to a gNB it has an
access-side route for, so a gNB on a subnet that is neither the access
network's own nor listed in ``ran_subnet`` still completes NG Setup and
establishes sessions, but receives no downlink traffic. The first entry
becomes the chart's ``ran.subnet`` and each further one a route via the
access gateway, so the values file does not need to be edited. For
example, if a second gNB is on 10.203.1.0/24:

.. code-block::

   core:
     networks:
       access:
         subnet: "10.21.61.0/24"
         gateway: "10.21.61.1"
         ran_subnet:
           - "10.202.1.0/24"             # first gNB network
           - "10.203.1.0/24"             # second gNB network

Entries must not overlap. gNBs on the access network's own subnet
(here 10.21.61.0/24) are reached directly and need no entry; do not
list that subnet, since a route for exactly that prefix replaces the
UPF's direct route and sends traffic to those gNBs through the
gateway. See :ref:`UPF Networking <upf-networking>` for details.
