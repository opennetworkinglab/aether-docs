Emulated RANs
------------------------

Aether can be exercised without any radio hardware by pairing SD-Core
with a RAN emulator. These blueprints generate workload that is
directed at SD-Core, making them a good way to verify a deployment,
scale the Core, or measure its performance before moving on to a
:doc:`Physical RAN </onramp/gnb>` or one of the :doc:`Software
Defined RANs </onramp/sdr>`. The emulators differ in the kind of
traffic they generate: gNBsim primarily stresses the Core's Control
Plane, while UERANSIM runs ``iperf3`` to measure User Plane (UPF)
throughput.

The following blueprints are currently available:

.. toctree::
   :maxdepth: 1

   gNBsim <gnbsim>
   UERANSIM <ueransim>
