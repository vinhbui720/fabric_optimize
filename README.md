# fabric_optimize

Personal workspace for studying and experimenting with **Geometric Fabrics** — a geometry-based approach to reactive motion generation for robot systems.

This repository bundles two upstream open-source projects as **git submodules** (read-only references — their content is not modified here):

| Submodule | Upstream Repository | Description |
|---|---|---|
| [`fabrics/`](./fabrics) | [tud-amr/fabrics](https://github.com/tud-amr/fabrics) | Core Geometric Fabrics library (single robot) |
| [`multi-robot-fabrics/`](./multi-robot-fabrics) | [tud-amr/multi-robot-fabrics](https://github.com/tud-amr/multi-robot-fabrics) | Extension to multi-robot coordination |

> **Note:** This repo does not fork or alter the upstream code. The submodules point to specific commits of the original repositories. All credit goes to the original authors at [TU Delft Autonomous Multi-robot Lab (AMR)](https://github.com/tud-amr).

---

## 📦 Repository Structure

```
fabric_optimize/
├── fabrics/                # Submodule → tud-amr/fabrics (single-robot fabrics)
│   ├── .fabric/            # Python venv (not committed)
│   ├── fabrics/            # Core library source
│   ├── examples/
│   ├── tutorial/
│   └── pyproject.toml
├── multi-robot-fabrics/    # Submodule → tud-amr/multi-robot-fabrics
│   ├── multi_robot_fabrics/
│   ├── examples/
│   └── pyproject.toml
├── requirements.txt        # Shared Python dependencies + Jupyter kernel
└── README.md
```

---

## ⚡ Setup on a New Machine

### 1. Clone with submodules

```bash
git clone --recurse-submodules git@github.com:vinhbui720/fabric_optimize.git
cd fabric_optimize
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

---

### 2. Create a Python virtual environment

```bash
cd fabrics
python3.10 -m venv .fabric
source .fabric/bin/activate
```

---

### 3. Install dependencies

```bash
pip install --upgrade pip
pip install -r ../requirements.txt
```

---

### 4. Install the `fabrics` package (editable mode)

```bash
# Inside the fabrics/ submodule directory
pip install -e ".[tutorials]"
```

For `multi-robot-fabrics`:

```bash
cd ../multi-robot-fabrics
pip install -e .
```

---

### 5. Register the Jupyter kernel

```bash
python -m ipykernel install --user --name fabrics --display-name "Python (fabrics)"
```

Verify:

```bash
jupyter kernelspec list
```

---

### 6. Launch JupyterLab

```bash
jupyter lab
```

Select the **Python (fabrics)** kernel when opening a notebook.

---

## 🔄 Keeping Submodules Up-to-Date

To pull the latest commits from upstream into a submodule:

```bash
cd fabrics
git fetch origin
git checkout main   # or the branch you track
cd ..
git add fabrics
git commit -m "chore: update fabrics submodule"
```

---

## 📚 Upstream References

### tud-amr/fabrics
- **Repo:** https://github.com/tud-amr/fabrics
- **Paper:** [Dynamic Optimization Fabrics for Motion Generation](https://arxiv.org/abs/2205.08454)

```bibtex
@misc{spahn2022fabrics,
  doi       = {10.48550/ARXIV.2205.08454},
  url       = {https://arxiv.org/abs/2205.08454},
  author    = {Spahn, Max and Wisse, Martijn and Alonso-Mora, Javier},
  title     = {Dynamic Optimization Fabrics for Motion Generation},
  publisher = {arXiv},
  year      = {2022},
}
```

### tud-amr/multi-robot-fabrics
- **Repo:** https://github.com/tud-amr/multi-robot-fabrics

---

## 🔗 Related Resources

- [Optimization Fabrics – Ratliff et al.](https://arxiv.org/abs/2008.02399)
- [Geometric Fabrics – NVIDIA Research](https://sites.google.com/nvidia.com/geometric-fabrics)
- [Nathan Ratliff Lecture Notes](https://www.nathanratliff.com/pedagogy/mathematics-for-intelligent-systems#lecture6)
