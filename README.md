# Geometric Modeling Projects

A comprehensive collection of computational geometry assignments covering mesh processing, point cloud analysis, and surface reconstruction techniques.

[![GitHub](https://img.shields.io/badge/GitHub-Geometric--Modeling_Projects-blue?logo=github)](https://github.com/behnoudshafizadeh/Geometric-Modeling_Projects)
![Python](https://img.shields.io/badge/Python-3.6+-blue)
![License](https://img.shields.io/badge/License-MIT-green)

**Repository:** https://github.com/behnoudshafizadeh/Geometric-Modeling_Projects

---

## 📋 Project Overview

This repository contains 4 advanced assignments implemented in Python using Jupyter Notebooks, focusing on fundamental and advanced geometric modeling concepts.

---

## 🎯 Assignment 1: Neighborhood Computations

**File:** `Assignment_1/Assignment_1.ipynb`

### Overview
Fundamental exploration of mesh topology and neighborhood relationships in triangle meshes.

### Key Topics Covered
- **Vertex-to-Face Relations**: Computing which faces are adjacent to each vertex
- **Vertex-to-Vertex Relations**: Building vertex adjacency lists from face connectivity
- **Mesh Shading**: Per-vertex normals computation and mesh visualization with wireframe rendering

### Test Models
- `bunny.off` - Stanford Bunny model
- `car.off` - Car model
- `coffeecup.off` - Coffee cup model

### Key Achievements
✅ Computed vertex-to-face and vertex-to-vertex adjacency using IGL (libigl) library  
✅ Implemented mesh explosion technique for proper shading with per-vertex normals  
✅ Visualized mesh topology using meshplot with multiple rendering modes  
✅ Successfully tested on multiple benchmark geometries

### Results & Documentation
📄 [Assignment 1 Full Report](Assignment_1/Assighnment%201_GM.pdf) - Complete assignment with results  
📄 [HelloWorld Submission](Assignment_1/1-HelloWorld.pdf) - Initial project documentation

### Tools & Libraries
- `igl` (libigl) - Geometry processing library
- `meshplot` - Interactive 3D mesh visualization
- `numpy` - Numerical computation

---

## 📊 Assignment 2: Point Cloud and Implicit Surface Fitting

**File:** `Assignment_2/Assigment 2_GM.ipynb`

### Overview
Point cloud processing and implicit surface fitting using Moving Least Squares (MLS) constraints.

### Key Topics Covered
- **Point Cloud Sampling**: Loading and normalizing vertex data as point clouds
- **Spatial Data Structures**: KD-Tree construction for efficient nearest neighbor queries
- **Constraint Setup**: Creating implicit surface constraints (points on surface with signed distances)
- **Implicit Surface Representation**: Setting up constraint equations for surface reconstruction

### Test Models
- `cat.off` - Cat model point cloud
- `luigi.off` - Luigi model point cloud

### Key Achievements
✅ Built efficient KD-Tree data structure for nearest neighbor search  
✅ Implemented MLS constraint generation with three types of constraints:
  - Central constraint: f(p) = 0 (points on surface)
  - Positive offset: f(p + εn) = +ε (points above surface)
  - Negative offset: f(p - εn) = -ε (points below surface)  
✅ Developed adaptive epsilon scaling based on bounding box diagonal  
✅ Proper handling of edge cases with second-nearest neighbor fallback

### Technical Highlights
- Computed per-vertex normals for constraint generation
- Used scipy's KDTree for scalable geometric queries
- Adaptive epsilon offset to avoid self-intersections

### Results & Documentation
📄 [Assignment 2 Full Report](Assignment_2/Assighnment%202_GM.pdf) - Complete assignment with results  
📄 [Implicit Surface Report](Assignment_2/2-Implicit.pdf) - Detailed implicit surface fitting results

---

## 🔧 Assignment 3: Mesh Smoothing & Normal Computations

**File:** `Assignment_3/Assigment3.ipynb` and `Assignment_3/smoothing.ipynb`

### Overview
Advanced normal computation methods and mesh smoothing techniques using differential geometry.

### Key Topics Covered
- **Standard Vertex Normals**: Simple averaging of adjacent face normals
- **Area-Weighted Normals**: Normals weighted by triangle area
- **Mean-Curvature Normals**: Normals computed using cotangent Laplacian matrices
- **Mesh Smoothing**: Laplacian smoothing and implicit surface methods

### Test Models
- `bumpy.off` - Bumpy surface for smoothing testing
- `cow.off` - Cow model for normal computation

### Output
- `explicit_output/` - Results from explicit smoothing methods
- `implicit_output/` - Results from implicit surface fitting approaches

### Key Achievements
✅ Implemented three normal computation methods with mathematical rigor  
✅ Computed cotangent Laplacian matrix for curvature-based analysis  
✅ Generated mass matrix (Voronoi areas) for proper weighting  
✅ Visualized normals as red lines overlaid on mesh geometry  
✅ Applied smoothing operations and saved processed geometries

### Advanced Techniques
- Sparse matrix operations for efficient computation
- Safe matrix inversion with epsilon handling for numerical stability
- Laplacian-based differential geometry computations

### Dependencies
- `igl` - Geometry operations (Laplacian, mass matrix)
- `numpy` - Numerical arrays
### Results & Documentation
📄 [Assignment 3 Full Report](Assignment_3/Assighnment%203_GM.pdf) - Complete assignment with results  
📄 [Discrete Differential Geometry Report](Assignment_3/3-DDG.pdf) - Advanced normal computation and smoothing results

- `pyvista` - 3D visualization
- `scipy.sparse` - Sparse matrix operations
- See `requirements.txt` for complete environment setup

---

## 🗺️ Assignment 4: Geodesic Graph Construction

**File:** `Assignment_4/Assigment4_GM.ipynb`

### Overview
Construction and analysis of geodesic graphs including both primal and dual mesh edges.

### Key Topics Covered
- **Geodesic Graph Building**: Creating graphs that respect mesh geometry
- **Primal Edges**: Direct connectivity along mesh edges
- **Dual Edges**: Cross-face connections through shared vertices
- **Angle-Weighted Distances**: Computing edge weights using angle information

### Test Models
- `cube.obj` - Simple cube for algorithm validation
- `bunny.off` & `bunny_small.off` - Test cases

### Key Achievements
✅ Built complete primal and dual edge graphs  
✅ Computed edge lengths using 3D Euclidean distance  
✅ Implemented angle-weighted distance computation between vertices across faces  
✅ Applied law of cosines for proper geodesic distance approximation  
✅ Generated adjacency lists for graph traversal algorithms

### Technical Highlights
- Edge-to-face mapping for topology queries
### Results & Documentation
📄 [Assignment 4 Full Report](Assignment_4/Assighnment%204_GM.pdf) - Complete assignment with results  
📄 [Geodesic Graph Report](Assignment_4/4-Geodesic.pdf) - Detailed geodesic graph construction and analysis

- Angle computation using dot products and arccosine
- Dual edge weight calculation using law of cosines: $c^2 = a^2 + b^2 - 2ab\cos(\alpha + \beta)$
- Efficiently avoided duplicate edges and adjacencies

---

## 📁 Data Organization

```
Geometric-Modeling_Projects/
│
├── Assignment_1/
│   ├── Assignment_1.ipynb
│   └── data/
│       ├── bunny.off
│       ├── car.off
│       └── coffeecup.off
│
├── Assignment_2/
│   ├── Assigment 2_GM.ipynb
│   └── data/
│       ├── cat.off
│       └── luigi.off
│
├── Assignment_3/
│   ├── Assigment3.ipynb
│   ├── smoothing.ipynb
│   ├── requirements.txt
│   ├── data/
│   │   ├── bumpy.off
│   │   └── cow.off
│   ├── explicit_output/
│   └── implicit_output/
│
└── Assignment_4/
    ├── Assigment4_GM.ipynb
    └── data/
        ├── bunny.off
        └── bunny_small.off
```

---

## 🛠️ Technology Stack

### Core Libraries
- **libigl (igl)** - Geometry processing algorithms and data structures
- **NumPy** - Numerical computing and array operations
- **SciPy** - Scientific computing (sparse matrices, spatial structures)
- **Trimesh** - Mesh processing and I/O

### Visualization
- **Meshplot** - Interactive WebGL-based 3D mesh visualization
- **PyVista** - VTK-based 3D plotting
- **Matplotlib** - Scientific plotting and visualization

### Development Environment
- **Python 3.6-3.11** - Programming language
- **Jupyter Notebook** - Interactive development environment

---

## 🎓 Learning Outcomes

By completing these assignments, you will understand:

1. **Mesh Representation** - How to work with triangle meshes and their topology
2. **Spatial Data Structures** - KD-Trees and adjacency relationships
3. **Differential Geometry** - Normal vectors, Laplacian operators, curvature
4. **Surface Reconstruction** - Implicit surface fitting and point cloud processing
5. **Graph Algorithms** - Geodesic computation and distance metrics
6. **Numerical Methods** - Sparse matrix operations and geometric computations

---

## 🚀 Usage

Each assignment is self-contained in its Jupyter Notebook. To run:

1. Install required packages (see Assignment_3/requirements.txt for reference)
2. Open the desired notebook in Jupyter
3. Ensure data files are present in the corresponding `data/` directory
4. Execute cells sequentially

For Assignment_3 smoothing work specifically:
```bash
pip install -r Assignment_3/requirements.txt
jupyter notebook Assignment_3/smoothing.ipynb
```

---

## 📝 Notes

- All mesh files use the OFF (Object File Format) or OBJ format
- Models are loaded and normalized as needed within each assignment
- Visualizations are interactive and can be manipulated with mouse controls
- Output files from Assignment_3 are stored in explicit/implicit output directories

---

## 👨‍💻 Author

Final Submission for Geometric Modeling Course (AULAWEB)

---

*Last Updated: April 2026*
