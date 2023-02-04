# Pybindings
The general idea is to swap out the `sol2` based Lua bindings for Pybind11 based bindings. Additionally, these bindings should live apart from the engine here, and should be `pip` installable, while the package itself will be built via `conda`.

**Required knowledge:** A good working understanding of Python-C bindings and some practical experience with Pybind11 (e.g. the tutorials will suffice). `C++` familiarity with libraries will be required to some extent, but will be taught on-the-fly.

**Project length:** 350 hours

**Difficulty level:** Medium-Hard

**Potential mentors:** Rohit Goswami, Amrita Goswami

# Couple to ASE
We should have helper functions to integrate with ASE / `cclib` and other generic interfaces for running and reading molecular dynamics trajectories on the python side.

**Required knowledge:** An understanding of molecular dynamics / reading the ASE documentation for the same; basic file i/o in `python`.

**Project length:** 175 hours

**Difficulty level:** Low-Medium

**Potential mentors:** Rohit Goswami, Amrita Goswami