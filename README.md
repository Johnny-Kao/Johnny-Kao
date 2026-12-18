# Hi there 👋

I'm **Johnny Kao**.

GitHub is where I pursue my interests beyond finance — exploring science, engineering, and technology through independent research and open-source contributions.

My background spans **finance, consulting, strategy, and cross-border systems**. My interests also include research and publishing. I've never liked staying in just one lane.

## ⚡ Current Focus

I conduct independent research and contribute upstream to open-source infrastructure across scientific computing, financial systems, cybersecurity, transportation, energy, and distributed systems.

My work focuses on performance, correctness, reliability, security, and governance — turning reproducible findings into validated engineering improvements and upstream contributions.

For the complete research portfolio, benchmarks, security disclosures, and contribution history, see [CoreFoundry](https://github.com/Johnny-Kao/CoreFoundry-Project).

## 🚀 Performance Highlights

Selected upstream contributions and performance research.

| Project | Domain | Contribution | Performance Gain |
|---|---|---|---:|
| [**pandas**](https://github.com/pandas-dev/pandas/pull/69916) | Data Analytics | Eliminated redundant checks in numeric conversion paths | **17–25%** |
| [**urllib3**](https://github.com/urllib3/urllib3/pull/5304) | HTTP Infrastructure | Reduced unnecessary memory copying during gzip decompression | **19–23%** |
| [**LZ4**](https://github.com/lz4/lz4/pull/1927) | Data Compression | Optimized execution overhead in compression paths | **10–25%** |
| [**packaging**](https://github.com/pypa/packaging/pull/1429) | Python Infrastructure | Reduced redundant processing in package metadata evaluation | **~13%** |
| [**reqwest**](https://github.com/seanmonstar/reqwest/pull/3116) | Rust Networking | Eliminated unnecessary HTTP header cloning | **8.5%** |
| [**Memray**](https://github.com/bloomberg/memray/pull/1035) | Memory Profiling | Reduced synchronization overhead in memory allocation tracking | **Up to 28%** |
| [**QuantLib**](https://github.com/lballabio/QuantLib/pull/2980) | Quantitative Finance | Eliminated redundant kernel evaluations in numerical computations | **1.70–1.94×** |
| [**attrs**](https://github.com/python-attrs/attrs/pull/1636) | Python Infrastructure | Reduced redundant type detection during nested sequence conversion | **Up to 3.33×** |

*Performance gains reflect workload-specific benchmarks, including execution time, CPU efficiency, and throughput.*
## 🛠️ Correctness, Reliability & Concurrency

### Correctness, Reliability & Concurrency

| Project | Domain | Contribution | Impact |
|---|---|---|---|
| [**NumPy**](https://github.com/numpy/numpy/pull/32787) | Scientific Computing | Preserved valid random generator state after failed reinitialization | Prevented interpreter crashes |
| [**SciPy**](https://github.com/scipy/scipy/pull/26225) | Numerical Computing | Fixed uninitialized iteration statistics across four C-based root-finding solvers | Restored accurate solver statistics |
| [**PostGIS**](https://github.com/postgis/postgis/pull/1201) | Geospatial Infrastructure | Prevented NaN elevation values from propagating to independent horizontal coordinates during affine transformations | Preserved spatial data integrity |
| [**MPICH**](https://github.com/pmodels/mpich/pull/8233) | Parallel Computing | Corrected byte-count reporting for noncontiguous parallel file reads beyond EOF | Eliminated incorrect MPI I/O counts |
| [**Kokkos**](https://github.com/kokkos/kokkos/pull/9725) | High-Performance Computing | Corrected arithmetic boundary checks in multidimensional parallel execution tile-size calculations | Eliminated signed integer overflow |
| [**PX4**](https://github.com/PX4/PX4-Autopilot/pull/29537) | Autonomous Flight Systems | Corrected protocol state handling during mission transfer timeouts | Restored reliable timeout recovery |
| [**ArduPilot / pymavlink**](https://github.com/ArduPilot/pymavlink/pull/1329) | Aerospace Communication | Corrected signature validation and timestamp update sequencing in the JavaScript MAVLink implementation | Preserved replay protection integrity |
| [**QuickFIX/J**](https://github.com/quickfix-j/quickfixj/pull/1363) | Financial Infrastructure | Corrected synchronous message write failure handling in the FIX protocol engine | Prevented false-positive write success |
| [**Python-Blosc2**](https://github.com/Blosc/python-blosc2/pull/713) | Scientific Data Compression | Resolved shared decompression context and concurrent NDArray read defects under free-threaded Python | Prevented data corruption and segmentation faults |
| [**Ames Stereo Pipeline**](https://github.com/NeoGeographyToolkit/StereoPipeline/pull/523) | Geospatial Computing | Corrected elevation inconsistencies caused by shifting raster processing windows | **7.77 m discrepancy → 0** |
| [**OpenQuake**](https://github.com/gem/oq-engine/pull/12195) | Seismic Risk Modelling | Restored omitted zero-loss scenarios in seismic loss curve statistics | **50% reduction in overstated loss estimates** |
| [**LISFLOOD**](https://github.com/ec-jrc/lisflood-code/pull/240) | Hydrological Modelling | Corrected excessive irrigation water allocation in hydrological simulations | **38,927 excess allocations → 0** |
| [**SBB**](https://github.com/SchweizerischeBundesbahnen/netzgrafik-editor-converter/pull/242) | Railway Infrastructure | Corrected silent omission of transit services during railway network conversion | Restored transport network connectivity |

*Quantified impacts reflect specific reproduced scenarios and regression tests.*
## 🔐 Security Research

| Project | Domain | Research Contribution | Vulnerability ID | Severity |
|---|---|---|---|---|
| **curl** | Network Infrastructure | Identified a TLS session resumption flaw in the Schannel backend | [CVE-2026-115529](https://curl.se/docs/CVE-2026-115529.html) | Low |
| **CERN ROOT** | Scientific Computing | Discovered a heap-buffer-overflow in RNTuple anchor decompression | [Upstream Fix](https://github.com/root-project/root/pull/23940) | Unrated |
| **OpenEMS** | Energy Infrastructure | Independently discovered and validated an authorization flaw across six releases | [GHSA-6hgq-w42w-26pg](https://github.com/advisories/GHSA-6hgq-w42w-26pg) | **Critical · 9.8** |
| **Vulnerability-Lookup** | Cybersecurity Infrastructure | Co-discovered an authentication bypass enabling account takeover | [CVE-2026-145249](https://www.cve.org/CVERecord?id=CVE-2026-145249) / [GCVE-1-2026-20017](https://vulnerability.circl.lu/vuln/GCVE-1-2026-20017) | Medium · 5.1 |

<details>
<summary><strong>🧭 Timeline Highlights</strong></summary>


- **2026** — 📊 Deepened upstream OSS work across scientific Python, systems, networking, profiling, compression, and security research. Expanded independent publishing and established JQPP.
- **2025** — 🚀 Moved from consulting into startup finance and corporate development, supporting a multi-billion-JPY fundraising extension and board-level decisions.
- **2024** — 🧭 Worked across digital transformation, AI adoption, future banking strategy, and RWA tokenization.
- **2022–2023** — 🌐 Worked on institutional digital assets, wealth management, payments, and emerging financial infrastructure.
- **2020** — 🧊 Code preserved in GitHub's **Arctic Code Vault**.
- **2019** — 🏦 Worked on virtual banking and cross-border financial infrastructure.
- **2015–2018** — 💳 Built and worked around payments, Bitcoin-linked card infrastructure, fintech, SaaS, and digital-asset systems.
- **2013** — 🤝 Volunteered in Tunisia.

</details>
