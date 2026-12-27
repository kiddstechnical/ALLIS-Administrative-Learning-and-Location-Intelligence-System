<div align="center">

# ALLIS — H384 Design

### Why ALLIS uses one common mathematical space

<br>

![H384](https://img.shields.io/badge/H384-ADOPTED-22c55e?style=for-the-badge)
![Dimensions](https://img.shields.io/badge/DIMENSIONS-384-7c3aed?style=for-the-badge)
![Named Subspaces](https://img.shields.io/badge/NAMED_SUBSPACES-NOT_PROVEN-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 📐 A shared space

Many ALLIS records turn the meaning of text into a list of 384 numbers. H384 gives those lists one clear mathematical home. It is the space of all lists with 384 real numbers. The design is adopted, and its twelve basic results pass in Lean.

A shared space works like a shared map grid. The grid lets people measure distance in the same way, but it does not say what each point means. A school and a spring can share a grid without being alike. The source and purpose of each record still matter.

```math
H_{384} = \mathbb{R}^{384}
```

---

# 📏 What the design covers

The adopted file defines the dimension, inner product, length, and distance. It also defines normalization, which scales a vector to a length of one. The zero vector stays zero because it has no direction. Each rule has a matching theorem.

A second file shows the space is complete, a needed property of a Hilbert space. It also adds rules for comparison and permission. Two records need compatible sources before their distance has meaning. A small distance never grants permission.

| Subject | Status |
|---|---|
| Dimension of 384 | Proven |
| Inner product, length, and distance | Proven |
| Normalization | Proven for exact real numbers |
| Completeness | Proven |
| Rounded computer numbers | Tested within limits · no exact proof |
| H_geo, H_p, and H_people as subspaces | Not proven |

---

# ⛔ Limits of the grid

Computers store rounded numbers. A theorem about exact numbers therefore does not cover every stored vector. Runtime checks can support a limited claim about particular records. They cannot stand in for a general proof.

The shared space also has no opinion about names. Calling a collection H_geo does not prove it forms a linear subspace. Such a claim would need its own rules for addition and scaling. Until then, each named domain is a governed view of information.

[H384 theorem registry](../../formal-verification/h384/theorem-registry.md) · [Projection rules](hilbert-projection-interfaces.md) · [Domain review plan](hilbert-qualification-plan.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/state-models/h384-formalization-plan.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
