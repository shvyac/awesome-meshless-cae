# Awesome Meshless CAE [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**English** | [日本語](README.ja.md)

> A curated list of CAE tools that work **without a traditional mesh** (meshless / mesh-free / mesh-light): particle methods, lattice Boltzmann, MPM, peridynamics, isogeometric analysis, voxel / immersed boundary, and AI surrogates.

## Contents

- [Particle Methods (SPH / MPS)](#particle-methods-sph--mps)
- [Lattice Boltzmann Method (LBM)](#lattice-boltzmann-method-lbm)
- [Meshfree Solid Mechanics (EFG / Peridynamics / MPM)](#meshfree-solid-mechanics-efg--peridynamics--mpm)
- [Voxel / Immersed Boundary](#voxel--immersed-boundary)
- [Isogeometric Analysis (IGA)](#isogeometric-analysis-iga)
- [AI / Surrogate Models](#ai--surrogate-models)
- [How to Choose](#how-to-choose)
- [Caveats](#caveats)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

Legend: 🆓 Open source (GitHub / GitLab) · 💼 Commercial

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Particle Methods (SPH / MPS)

Best for free surface, splashing, sloshing, lubrication, large deformation.

- 🆓 [DualSPHysics](https://github.com/DualSPHysics/DualSPHysics) ![](https://shvyac.github.io/b/DualSPHysics/DualSPHysics.svg) - GPU-accelerated SPH solver.
- 🆓 [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) ![](https://shvyac.github.io/b/InteractiveComputerGraphics/SPlisHSPlasH.svg) - SPH fluid simulation library.
- 🆓 [PySPH](https://github.com/pypr/pysph) ![](https://shvyac.github.io/b/pypr/pysph.svg) - Python framework for SPH.
- 🆓 [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) ![](https://shvyac.github.io/b/Xiangyu-Hu/SPHinXsys.svg) - C++ multi-physics SPH library (fluid-structure interaction, solid dynamics, SYCL GPU).
- 🆓 [TrixiParticles.jl](https://github.com/trixi-framework/TrixiParticles.jl) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/trixi-framework/TrixiParticles.jl.svg) - Julia framework for particle-based multiphysics (SPH) simulations.
- 🆓 [diffSPH](https://github.com/tum-pbs/diffSPH) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/tum-pbs/diffSPH.svg) - Differentiable SPH in PyTorch (GPU) for adjoint optimization and machine learning.
- 💼 [Particleworks](https://prometech.co.jp/en/) - MPS-based particle solver (Prometech).
- 💼 [Altair nanoFluidX](https://help.altair.com/hwcfdsolvers/nfx/topics/nanofluidx/overview_nanofluidx_r.htm) - GPU SPH for powertrain / e-motor lubrication (Altair, now part of Siemens).
- 💼 [LS-DYNA (SPH)](https://www.ansys.com/products/structures/ansys-ls-dyna) - SPH for fluid-structure interaction and high-speed impact.

## Lattice Boltzmann Method (LBM)

Best for external aerodynamics and aeroacoustics on complex geometry with fast pre-processing.

- 🆓 [Palabos](https://gitlab.com/unigespc/palabos) - Parallel lattice Boltzmann solver; multi-GPU version based on C++ standard parallelism.
- 🆓 [waLBerla](https://www.walberla.net) - Massively parallel LBM framework.
- 🆓 [OpenLB](https://www.openlb.net) - Open source LBM library (release 1.9, Dec 2025; GPU support via CUDA and HIP/ROCm).
- 🆓 [Sailfish](https://github.com/sailfish-team/sailfish) ![](https://shvyac.github.io/b/sailfish-team/sailfish.svg) - GPU LBM (no longer actively maintained).
- 🆓 [XLB](https://github.com/Autodesk/XLB) ![](https://shvyac.github.io/b/Autodesk/XLB.svg) - Differentiable lattice Boltzmann in Python (JAX / NVIDIA Warp) for physics-based ML, with multi-GPU and multi-resolution support in v0.3 (Autodesk).
- 🆓 [FluidX3D](https://github.com/ProjectPhysX/FluidX3D) ![](https://shvyac.github.io/b/ProjectPhysX/FluidX3D.svg) - Fast, memory-efficient LBM on any GPU / CPU via OpenCL (source-available; free for non-commercial use only).
- 🆓 [lettuce](https://github.com/lettucecfd/lettuce) ![](https://shvyac.github.io/b/lettucecfd/lettuce.svg) - PyTorch-based lattice Boltzmann framework; 0.3.0 adds a native CUDA code-generation backend (`pip install lettucecfd`).
- 💼 [Dassault PowerFLOW](https://www.3ds.com/products/simulia/powerflow) - Automotive aerodynamics / aeroacoustics.
- 💼 [Simcenter XFlow](https://plm.sw.siemens.com/en-US/simcenter/fluids-thermal-simulation/xflow/) - LBM CFD (Siemens).

## Meshfree Solid Mechanics (EFG / Peridynamics / MPM)

Best for fracture, crack propagation, soil / granular flow, extreme deformation.

- 🆓 [Peridigm](https://github.com/peridigm/peridigm) ![](https://shvyac.github.io/b/peridigm/peridigm.svg) - Peridynamics code (Sandia).
- 🆓 [PeriPy](https://github.com/alan-turing-institute/PeriPy) ![](https://shvyac.github.io/b/alan-turing-institute/PeriPy.svg) - Python peridynamics (no longer actively maintained; last commit 2021).
- 🆓 [Peridynamics.jl](https://github.com/kaipartmann/Peridynamics.jl) ![](https://shvyac.github.io/b/kaipartmann/Peridynamics.jl.svg) - Julia package for parallel (multithreaded / MPI) peridynamics simulations of fracture.
- 🆓 [PeriLab.jl](https://github.com/PeriHub/PeriLab.jl) ![](https://shvyac.github.io/b/PeriHub/PeriLab.jl.svg) - Julia peridynamics simulation framework (fracture, HPC; the additive-manufacturing module is licensed).
- 🆓 [CabanaPD](https://github.com/ORNL/CabanaPD) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/ORNL/CabanaPD.svg) - Performance-portable peridynamics (and DEM) code built on Cabana / Kokkos for HPC and GPUs (ORNL).
- 🆓 [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) ![](https://shvyac.github.io/b/yuanming-hu/taichi_mpm.svg) - High-performance MPM on Taichi.
- 🆓 [Taichi](https://github.com/taichi-dev/taichi) ![](https://shvyac.github.io/b/taichi-dev/taichi.svg) - Parallel programming language used by many MPM / particle codes.
- 🆓 [CB-Geo MPM](https://github.com/cb-geo/mpm) ![](https://shvyac.github.io/b/cb-geo/mpm.svg) - High-performance parallel material point method (C++) for geomechanics.
- 🆓 [MPM3D-F90](https://github.com/xzhang66/MPM3D-F90) ![](https://shvyac.github.io/b/xzhang66/MPM3D-F90.svg) - Open source Fortran code for the three-dimensional material point method.
- 🆓 [Matter](https://github.com/larsblatny/matter) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/larsblatny/matter.svg) - C++ material point method solver for granular matter with elasto-viscoplastic rheologies.
- 🆓 [GeoTaichi](https://github.com/Yihao-Shi/GeoTaichi) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Yihao-Shi/GeoTaichi.svg) - Taichi-powered GPU simulator for geophysical problems (MPM, DEM, IGA, FEM coupling).
- 🆓 [MPM-Geomechanics](https://github.com/fabricix/MPM-Geomechanics) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/fabricix/MPM-Geomechanics.svg) - Open source MPM simulator for large-deformation soils and rocks (slope stability, landslides, tailings dams).
- 🆓 [Anura3D](https://www.anura3d.com) - MPM for geomechanics (open-source version: [GitHub](https://github.com/Anura3D/Anura3D_OpenSource) ![](https://shvyac.github.io/b/Anura3D/Anura3D_OpenSource.svg)).
- 💼 [LS-DYNA (EFG)](https://www.ansys.com/products/structures/ansys-ls-dyna) - Element-Free Galerkin for large-deformation solids.

## Voxel / Immersed Boundary

Best for fast early-stage design evaluation straight from CAD.

- 💼 [Altair Inspire](https://altair.com/inspire) - Simulation-driven design from CAD geometry (Altair, now part of Siemens).
- 💼 [Ansys Discovery](https://www.ansys.com/products/3d-design/ansys-discovery) - Real-time simulation with interactive modeling.

## Isogeometric Analysis (IGA)

Uses CAD NURBS geometry directly, removing geometric approximation from meshing.

- 🆓 [igakit](https://github.com/dalcinl/igakit) ![](https://shvyac.github.io/b/dalcinl/igakit.svg) - Python toolkit for IGA.
- 🆓 [GeoPDEs](https://github.com/rafavzqz/geopdes) ![](https://shvyac.github.io/b/rafavzqz/geopdes.svg) - Octave/MATLAB IGA package.
- 🆓 [G+Smo](https://github.com/gismo/gismo) ![](https://shvyac.github.io/b/gismo/gismo.svg) - C++ IGA library.
- 💼 [LS-DYNA (IGA)](https://www.ansys.com/products/structures/ansys-ls-dyna) - Isogeometric elements.

## AI / Surrogate Models

Instant prediction after training. Training data usually comes from conventional mesh-based CAE.

- 🆓 [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) ![](https://shvyac.github.io/b/NVIDIA/physicsnemo.svg) - Physics-ML framework.
- 🆓 [neuraloperator](https://github.com/neuraloperator/neuraloperator) ![](https://shvyac.github.io/b/neuraloperator/neuraloperator.svg) - Fourier Neural Operators and related models.
- 🆓 [DeepXDE](https://github.com/lululxvi/deepxde) ![](https://shvyac.github.io/b/lululxvi/deepxde.svg) - Physics-informed neural networks (PINNs).
- 💼 [Ansys SimAI](https://www.ansys.com/products/ai/simai) - Cloud AI surrogate (Ansys, now part of Synopsys).
- 💼 [Altair physicsAI](https://altair.com/physicsai) - AI surrogate inside HyperWorks (Altair, now part of Siemens).
- 💼 [Neural Concept](https://www.neuralconcept.com) - Engineering deep learning platform.

## How to Choose

| Need | Method |
|------|--------|
| Large deformation, free surface, splash | SPH / MPS |
| External aero, aeroacoustics | LBM |
| Fracture, crack growth | Peridynamics / EFG |
| Soil, granular, extreme deformation | MPM |
| Fast early-stage design | Voxel / AI surrogate |
| Certified structural strength | Conventional FEM (still mainstream) |

## Caveats

- Meshless saves pre-processing, but boundary conditions, particle count (cost), and validation remain challenges.
- Many OSS research codes lack verified, standards-compliant validation; commercial tools are the norm in production automotive CAE.
- Some OSS projects are no longer maintained. Check the last commit before adopting.
- Links may change. Please open a PR if you find a broken one.

## Related Lists

Other curated lists on CAE and simulation (none focus on meshless methods specifically):

- [qd-cae/awesome-CAE](https://github.com/qd-cae/awesome-CAE) ![](https://shvyac.github.io/b/qd-cae/awesome-CAE.svg) - CAE frameworks, libraries and software in general.
- [kimimgo/awesome-ai-cae](https://github.com/kimimgo/awesome-ai-cae) ![](https://shvyac.github.io/b/kimimgo/awesome-ai-cae.svg) - AI-ready CAE tools (CFD, FEA, SPH, DEM, neural operators, PINNs, MCP servers).
- [anlijun/awesome-CAE-software](https://github.com/anlijun/awesome-CAE-software) ![](https://shvyac.github.io/b/anlijun/awesome-CAE-software.svg) - CAE software across the full workflow, including AI.
- [shvyac/awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/shvyac/awesome-cad-cam-cae.svg) - CAD / CAE topics (same maintainer).
- [tkoyama010/awesome-lattice-boltzmann-method](https://github.com/tkoyama010/awesome-lattice-boltzmann-method) ![](https://shvyac.github.io/b/tkoyama010/awesome-lattice-boltzmann-method.svg) - Lattice Boltzmann method resources (no description yet).
- [tkoyama010/awesome-open-source-cae](https://github.com/tkoyama010/awesome-open-source-cae) ![](https://shvyac.github.io/b/tkoyama010/awesome-open-source-cae.svg) - Open source CAE (not updated since 2023).

## Contributing

Pull requests are welcome. Please add one tool per line with a short description and mark it 🆓 or 💼. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
