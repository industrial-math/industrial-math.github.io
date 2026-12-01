---
title: Hyperbolic conservation laws
summary: Meshfree and particle methods, high-order schemes and kinetic models.
order: 1
software: [hypercloudcore, hypercloud, meshfree-solver-paper, 1d-bgk, 1d-relaxation-system, 2d-bgk, 2d-relaxation-system, bhote-koshi-flood-nepal]
---

We develop meshfree and particle methods, high-order schemes and kinetic models for hyperbolic systems.

Our solvers work on scattered point clouds, so no mesh has to be generated. Moving least-squares reconstructions provide high-order derivatives, stabilised by a posteriori order detection (MOOD). Stiff source terms, such as kinetic relaxation, are handled with implicit-explicit time integration.

For the BGK model in the low-Mach, small-Knudsen scaling, we compare meshfree arbitrary Lagrangian–Eulerian solvers of the kinetic equation with asymptotic-preserving solvers of its relaxation (moment) system, in one and two space dimensions. The Finite Pointset Method is also applied to debris floods in steep mountain valleys, with a two-phase shallow-water model and nested three-dimensional simulations of the Bhote Koshi flood of August 2026 in Nepal.
