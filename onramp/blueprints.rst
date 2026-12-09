Blueprint Overview
-----------------------

OnRamp refers to each configuration of Aether it knows how to deploy
as a *blueprint*. The :doc:`Quick Start </onramp/start>` section
describes the simplest such blueprint, and the pages in this part of
the Guide document the rest, starting with the :doc:`Emulated RAN
</onramp/gnbsim>` and :doc:`Physical RAN </onramp/gnb>` blueprints.
Each blueprint is defined by a combination of Ansible components:

* A ``vars/main-<blueprint>.yml`` file, checked into the
  ``aether-onramp`` repo, is the "root" of the blueprint
  specification.

* A ``hosts.ini`` file, documented by example, specifies the target
  servers required by the blueprint.

* A set of Make targets, defined in a component directory under
  ``deps`` and imported into OnRamp's global Makefile, provides
  commands to install and uninstall the blueprint.

* (Optional) A new ``aether-<blueprint>`` repo defines the Ansible Roles
  and Playbooks required to deploy a new component.

* (Optional) New Roles, Playbooks, and Templates, checked to existing
  component directories under ``deps``, customize existing components
  for integration with the new blueprint. To support blueprint
  independence, these elements are intentionally kept "narrow",
  rather than glommed onto an existing element.

* (Optional) Any additional hardware (beyond the Ansible-managed
  Aether servers) required to support the blueprint.

* (Optional) Automated integration-test coverage verifies that the
  blueprint successfully deploys Aether.

The above list also establishes the requirements for adding new
blueprints to OnRamp. The community is to encourage to contribute (and
maintain) new Aether configurations and deployment scenarios.\ [#]_
The pages that follow document the blueprints contributed to-date;
the concluding subsection of this page gives a set of guidelines for
creating new blueprints. For a summary of all available blueprints, see
the :doc:`Quick Reference </onramp/ref>`.

.. [#] Not all possible configurations of Aether require a
       blueprint. There are other ways to add variability, for
       example, by documenting simple ways to modify an existing
       blueprint.  Selecting an alternative ``core.values_file`` is a
       common example.

Finally, because some blueprints include features that are not
compatible with simple configurations like *Quick Start*, it is
sometimes necessary to install/uninstall Aether using a set of narrow
Make targets (e.g., ``5gc-upf-install``) rather than a single broad
target (e.g., ``aether-5gc-install``). Such situations are documented
on the corresponding blueprint pages.

Guidelines for Blueprints
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Blueprints define alternate "on ramps" for using Aether. They are
intended to provide users with different starting points, depending on
the combination of features they are most interested in. The intent is
also that users eventually "own" their own customized blueprint, for
example by combining features from more than one of the set
distributed with OnRamp. Not all such combinations are valid, and not
all valid combinations have been been tested.  This is why there is
not currently one uber-blueprint that satisfies all requirements.

Users are encourage to contribute new blueprints to the official
release, for example by adding one or more new features/capabilities,
or possibly by demonstrating how to deploy a different combination of
existing features. In addition to meeting the general definition of a
blueprint (as introduced at the start of this page), we
recommend the following guidelines.

* Use Ansible best-practices for defining playbooks. This means using
  Ansible plugins rather than invoking shell scripts, whenever
  possible.

* Avoid embedding configuration parameters in Ansible playbooks.
  Such parameters should be collected in either ``vars/main-<blueprint>.yml``
  or a component-specific configuration file, depending on their
  purpose (see next item).

* Avoid exposing too many variables in
  ``vars/main-<blueprint>.yml``. Their main purpose is to direct how
  Ansible deploys Aether, and not to configure the individual
  subsystems of a given deployment. The latter details are best
  defined in component-specific configuration files (e.g., values
  override files), which can then be referenced by
  ``vars/main-<blueprint>.yml``. The exception is variables that
  enable/disable a particular feature. A good example is
  ``oai.simulation``.

* Keep blueprints narrow. One of their main values is to document (in
  code) how a particular feature is enabled and configured. Introduce
  new roles to keep playbooks narrow.  Introduce new values override
  files (and other config files) to keep each configuration narrow.
  Introduce new ``vars/main-<blueprint>.yml`` files to document how a
  single feature is deployed. The exception is "combo" blueprints that
  combine multiple existing features (already enabled by
  single-feature blueprints) to deploy a comprehensive solution.
