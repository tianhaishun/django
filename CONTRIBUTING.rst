======================
Contributing to Django
======================

As an open source project, Django welcomes contributions of many forms.

Examples of contributions include:

* Code patches
* Documentation improvements
* Bug reports and patch reviews

Extensive contribution guidelines are available in the repository at
``docs/internals/contributing/``, or online at:

https://docs.djangoproject.com/en/dev/internals/contributing/

**Warning: non-trivial pull requests (anything more than fixing a typo) without
Trac tickets will be closed!** `Please file a ticket`__ to suggest changes.

__ https://code.djangoproject.com/newticket

Django uses Trac to keep track of bugs, feature requests, and associated
patches because GitHub doesn't provide adequate tooling for its community.
Patches can be submitted as pull requests, but if you don't file a ticket,
it's unlikely that we'll notice your contribution.

Code of Conduct
===============

As a contributor, you can help us keep the Django community open and inclusive.
Please read and follow our `Code of Conduct <https://www.djangoproject.com/conduct/>`_.

GitHub Actions security maintenance
===================================

To reduce supply-chain risk, Django pins core GitHub Actions to immutable
commit SHAs in workflow files instead of relying on floating references such as
``@v4``, ``@v5``, or ``@stable``.

Why pin SHAs
------------

* A tag can be moved, but a commit SHA cannot.
* Pinning makes CI behavior reproducible across runs.
* Auditing and incident response are easier when the exact action revision is
  explicit.

Each pinned ``uses:`` entry also includes an inline comment with the upstream
release tag (for example, ``# v4.2.2``) to make future upgrades readable.

Unified upgrade window
----------------------

Action SHA updates should be done in a single monthly maintenance window
(recommended: first week of each month), and grouped into one pull request.
Avoid ad-hoc one-off bumps unless needed for security fixes.

When updating:

#. Update all core action pins together.
#. Keep the release-tag comments in sync with the new SHAs.
#. Run the relevant CI checks before merging.
