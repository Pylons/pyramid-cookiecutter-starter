Releasing
=========

This cookiecutter is not published to PyPI and has no tags.
A "release" is a branch that tracks a release of Pyramid.
Pyramid's RELEASING.rst says *when* to do each step below; this document says *how*.

Branches
--------

Each branch pins what it is tested against, and its README badge, to match its purpose:

=================  ======================================  ==============================================
Branch             README badge and alt text               ``OVERRIDE_PYRAMID`` in ``ci-tests.yml``
=================  ======================================  ==============================================
``main``           ``?branch=main``, "main CI Status"      ``git+https://github.com/Pylons/pyramid@main``
``X.Y-branch``     ``?branch=X.Y-branch``,                 ``git+https://github.com/Pylons/pyramid@X.Y-branch``
                   "X.Y-branch CI Status"                  until Pyramid X.Y is released, then ``pyramid==X.Y.*``
``latest``         ``?branch=latest``, "latest CI Status"  ``""``, the latest release of Pyramid on PyPI
=================  ======================================  ==============================================

``OVERRIDE_PYRAMID`` is read by ``tests/test_it.py``: a pip requirement, a local checkout of Pyramid, or empty for the latest release on PyPI.
Testing against Pyramid from git means that changes in Pyramid that break generated projects are found before Pyramid releases them.
``pyramid==X.Y.*`` keeps an older release branch on its own Pyramid series after newer ones are released.
It does not match pre-releases, so keep the git URL until the final release.

Changes land on ``main`` first, through pull requests.
Backport a change to a release branch only if it applies to that release, then update ``latest`` from the newest release branch (see below).
Dependabot only targets ``main``, so backport GitHub Actions updates by hand.

Create a release branch
-----------------------

Do this when Pyramid creates its ``X.Y-branch``.
Pyramid's docs for X.Y tell users to run ``cookiecutter gh:Pylons/pyramid-cookiecutter-starter --checkout X.Y-branch``, so that branch must exist by the time they are published.

- Make sure ``main`` is ready for Pyramid X.Y, and that CI on ``main`` passes against Pyramid's ``main``.
  Supported Python versions in ``ci-tests.yml``, ``tox.ini``, ``README.rst`` and ``requires-python`` in ``{{cookiecutter.repo_name}}/pyproject.toml`` should match Pyramid X.Y.

- In ``CHANGES.txt`` on ``main``, rename the ``unreleased`` heading to ``X.Y (unreleased)``.

- Create the branch from ``main``::

    $ git checkout main
    $ git pull
    $ git checkout -b X.Y-branch

- On the release branch only, make the branch-specific changes:

  - In ``.github/workflows/ci-tests.yml``, set ``OVERRIDE_PYRAMID`` to ``git+https://github.com/Pylons/pyramid@X.Y-branch``.

  - In ``README.rst``, change the badge's ``?branch=main`` to ``?branch=X.Y-branch``, and its alt text to ``X.Y-branch CI Status``.

- Commit, and push the branch::

    $ git push origin X.Y-branch

- Check that CI on ``X.Y-branch`` runs against Pyramid's ``X.Y-branch``.
  The log of the ``Running tox`` step shows pip cloning it.

- On ``main``, add a new ``unreleased`` heading above ``X.Y (unreleased)`` in ``CHANGES.txt`` for the next release.
  Nothing else changes on ``main``: it keeps testing against Pyramid's ``main``.

When you merge a change from ``main`` into a release branch, keep the release branch's versions of the badge and ``OVERRIDE_PYRAMID``.

Pyramid pre-releases (X.YaN, X.YbN, X.YrcN)
-------------------------------------------

Nothing changes here.
``X.Y-branch`` keeps testing against Pyramid's ``X.Y-branch`` from git, and ``latest`` stays on the previous release.

Pyramid final release (X.Y)
---------------------------

- On ``X.Y-branch``, opt in to testing the release instead of git.
  In ``.github/workflows/ci-tests.yml``, set ``OVERRIDE_PYRAMID`` to ``pyramid==X.Y.*``.

- In ``CHANGES.txt``, replace ``X.Y (unreleased)`` with ``X.Y (YYYY-MM-DD)`` on both ``X.Y-branch`` and ``main``.

- Push ``X.Y-branch``, and check that CI passes against the release on PyPI.

- Update ``latest`` from ``X.Y-branch`` (see below).

Pyramid bugfix releases (X.Y.Z) need no changes here: ``pyramid==X.Y.*`` and ``latest`` pick them up.

Update ``latest``
-----------------

``latest`` is GitHub's default branch, and what ``cookiecutter gh:Pylons/pyramid-cookiecutter-starter`` uses without ``--checkout``.
It follows the newest final release branch.
Update it after that release branch's final release, and again whenever a change is backported to it.

- Merge the release branch into ``latest``::

    $ git checkout latest
    $ git pull
    $ git merge X.Y-branch

- Check that the merge kept the ``latest`` versions of the branch-specific settings, and fix them if it did not.
  The first merge from a new release branch usually brings that branch's versions in:

  - In ``.github/workflows/ci-tests.yml``, ``OVERRIDE_PYRAMID`` is ``""``.

  - In ``README.rst``, the badge is ``?branch=latest``, and its alt text is ``latest CI Status``.

- Push ``latest``, and check that CI passes::

    $ git push origin latest
