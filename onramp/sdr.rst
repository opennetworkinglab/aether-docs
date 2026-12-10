Software Defined RANs
------------------------

Aether can be paired with several open source, software-based 5G RAN
stacks. Unlike the :doc:`Emulated RAN </onramp/emulated>` blueprints,
which only generate workload for SD-Core, these blueprints deploy a
full gNB implementation in software. Each can run in simulation mode
(with a software UE) or drive a USRP software-defined radio to connect
off-the-shelf UEs; srsRAN and OCUDU additionally support split 7.2
fronthaul to O-RAN radio units. In every case, OnRamp installs both
the Aether Core and the RAN stack, plus the networking needed to
interconnect the two.

.. note:: srsRAN 5G is now OCUDU. The srsRAN 5G blueprint is retained
    for existing users, but no new improvements are being made to it;
    new deployments should use the OCUDU blueprint.

The following blueprints are currently available:

.. toctree::
   :maxdepth: 1

   OCUDU <ocudu>
   srsRAN 5G <srsran>
   OAI 5G RAN <oai>
