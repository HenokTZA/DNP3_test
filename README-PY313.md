# Python 3.13 Compatibility Notes

This patch modernizes the build for Python 3.13:

- Adds **pyproject.toml** (PEP 517) and requires **pybind11 >= 2.13** (Python 3.13 support).
- Removes deprecated `distutils` usage in **setup.py** and replaces it with `packaging.version`.
- Updates **CMakeLists.txt** to prefer a system-installed pybind11>=2.13 and to error if a vendored, older pybind11 is detected.
- Keeps the vendored **deps/dnp3** flow unchanged; make sure the submodule is present.

## Quick build (Linux/macOS)

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -U pybind11>=2.13 cmake ninja packaging
git submodule update --init --recursive   # make sure deps/dnp3 is present

# build & install
pip install . -v
```

## Windows (PowerShell)

```ps1
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -U "pybind11>=2.13" "cmake>=3.18" packaging
git submodule update --init --recursive

pip install . -v
```

## Notes

- If you prefer to vendor pybind11, drop a fresh release (>= 2.13) in `deps/pybind11`.
- If you see linker errors, ensure your compiler toolchain supports C++14+ and that `deps/dnp3` is fully synced.
- Some example scripts use legacy logging constants (e.g., `openpal.Level`). Use `from pydnp3 import opendnp3; levels = opendnp3.levels.ALL`.
