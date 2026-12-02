# Iago Fernández

**BSc in Computer Engineering and BSc in Mathematics**  
Santiago de Compostela / Vigo, Spain  

[Website](https://iagofernandez.dev) · [LinkedIn](https://linkedin.com/in/iago-fernandez-perlo/) · [Curriculum Vitae](assets/Iago_Fernandez_CV_EN.pdf) · [Contact](https://iagofernandez.dev/contact)

---

### Overview

Software engineer and researcher focused on low-level systems engineering (C, C++, Rust), mathematical optimization, and high-performance computing (HPC). My work centers on memory hierarchy, concurrency, and translating mathematical methods into reliable, cache-efficient software.

Currently working as a Software Engineering Intern and Researcher at [RAPOSa](https://raposa.usc.es/) (CITMAga), developing native C++ solver interfaces, conic input pipelines, and parallel branch-and-bound code benchmarked on the CESGA supercomputer. Previously completed a software engineering internship at [Technica Engineering Spain](https://technica-engineering.de/) working on streaming Python MCP services, automotive network protocol evaluation, and CI/CD security checks.

I am finishing both degrees at Universidade de Santiago de Compostela, targeting engineering roles where low-level computing and a strong mathematical foundation reinforce each other.

---

### Technical Competencies

* **Primary Languages:** C++ (17/20), C, Rust, Python.
* **Low-Level and Systems:** POSIX APIs, Linux `epoll` asynchronous I/O, multithreaded concurrency, lock-free data structures, L1/L2 cache locality, bitwise manipulation.
* **Mathematics and Optimization:** Non-linear solvers (NLP), conic and semidefinite optimization (SOCP, SDP), Reformulation-Linearization Technique (RLT), branch-and-bound search trees, numerical linear algebra.
* **Infrastructure and Tooling:** Linux (Arch, Debian), CMake, Make, Ninja, Cargo, GDB, Valgrind, Docker, WireGuard, Nginx, PostgreSQL, Git, GitLab CI/CD, Pyomo, PyPI.
* **Spoken Languages:** Spanish (Native), Galician (Native), English (Full professional proficiency / C1).

---

### Selected Projects

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[pyomo-conic](https://github.com/iago-fernandez/pyomo-conic)** | Python, Pyomo, PyPI | Open-source package published on [PyPI](https://pypi.org/project/pyomo-conic/) extending `pyomo.environ` with SOCP and SDP constraint primitives and synchronized CBF and AMPL export for solvers such as Clarabel, MOSEK, and RAPOSa. |
| **[async-network-engine](https://github.com/iago-fernandez/async-network-engine)** | C, Linux, epoll | Asynchronous TCP server built on the POSIX Reactor pattern using edge-triggered `epoll`, a custom binary protocol, a dynamic worker thread pool, `TCP_NODELAY`, and stack-based small buffer optimization. |
| **[3d-game-of-life](https://github.com/iago-fernandez/3d-game-of-life)** | C++17, OpenGL 3.3 | 2D and 3D cellular automata simulation on a toroidal manifold (`T^2`) using modern C++17 RAII, cache-contiguous memory layouts, `GL_R8` textures, and an ImGui control interface. |
| **[home-library-api](https://github.com/iago-fernandez/home-library-api)** / **[app](https://github.com/iago-fernandez/home-library-app)** | Rust, Axum, PostgreSQL, SvelteKit | Self-hosted library platform pairing an asynchronous Tokio/Axum/SQLx backend (compile-time verified SQL, Argon2id/JWT auth, CSV/XML/PDF export) with a static SvelteKit PWA client. |
| **[homelab](https://github.com/iago-fernandez/homelab)** | Linux, Docker, WireGuard | Self-hosted bare-metal Linux server running 24/7 behind a VPN-only WireGuard perimeter, with isolated Docker networks, Nginx reverse proxying, and NUT UPS power management. |

Additional repositories, including [portfolio-website](https://github.com/iago-fernandez/portfolio-website) and [dfa-visualizer](https://github.com/iago-fernandez/dfa-visualizer), are listed in the [repositories tab](https://github.com/iago-fernandez?tab=repositories).

---

### Experience

* **Software Engineering Intern / Researcher** at [RAPOSa](https://raposa.usc.es/) (CITMAga) (Oct 2025 - Present)  
  Migrated the C++ core to direct in-memory APIs for non-linear solvers (IPOPT, KNITRO), cutting local optimization time by around 15%. Integrated the Clarabel conic solver (C++/Rust) natively for SOCP and SDP relaxations, built the conic input and export pipeline (`pyomo-conic` on PyPI) supporting AC-OPF workflows, and parallelized the C++ branch-and-bound tree on the CESGA supercomputer (results presented at IFORS 2026).
* **Software Engineering Intern** at [Technica Engineering Spain](https://technica-engineering.de/) (Jun 2026 - Sep 2026)  
  Built a Python MCP server (FastAPI, FastMCP) with HTTP streaming through Nginx and token authentication, modeled automotive network specifications (SOME/IP, TCP/IP, UDP, TLS) with weighted evaluation logic, and integrated automated secret-scanning gates into GitLab CI/CD.

---

### Education

* **BSc in Computer Engineering and BSc in Mathematics** at Universidade de Santiago de Compostela (Sep 2020 - Jun 2027)  
  Bachelor's theses on conic input pipelines and solver integration for AC-OPF workflows (Mathematics) and multi-core C++ parallelization of a global optimization solver on CESGA (Computer Engineering).
* **Erasmus+ Exchange Program** at University of Lodz, Poland (Oct 2025 - Jun 2026)  
  Completed coursework in information security, artificial intelligence, and advanced analysis in an international English-speaking environment.

---

### Focus and Next Steps

Currently focused on core C++ solver engineering at RAPOSa and completing both undergraduate theses at USC.

Open to software engineering and research roles starting in 2027 that combine low-level systems programming (C, C++, Rust) with a strong mathematical foundation, including systems engineering, high-performance computing, quantitative and algorithmic engineering, scientific software, and core infrastructure.
