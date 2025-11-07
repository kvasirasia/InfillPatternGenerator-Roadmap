# Comprehensive Development Roadmap: Decorative Infill Pattern Generation System

## 1. Introduction and System Goal

This roadmap outlines the technical architecture and implementation strategy for an open-source system designed to procedurally generate complex, decorative infill patterns within arbitrary, user-defined vector shapes. The primary application is for CNC/laser etching, engraving, and other vector-based manufacturing processes.

The system's core challenge is to seamlessly integrate diverse pattern generation algorithms (e.g., geometric, tile-based, procedural) with robust computational geometry techniques to ensure the resulting vector output is perfectly constrained by the input boundary shape.

## 2. System Architecture: The Pattern Generation Pipeline

The proposed system architecture is a modular, three-stage pipeline designed for flexibility, scalability, and clean separation of concerns.

### 2.1. Architecture Overview

| Stage | Component | Primary Function | Key Technologies |
| :--- | :--- | :--- | :--- |
| **Stage 1: Input & Pre-processing** | **Shape Boundary Loader** | Ingests the vector boundary (e.g., a knife handle profile) and converts it into a standardized computational geometry object (e.g., a `Shapely` Polygon). | Python (`Shapely`, `SVG/DXF Parsers`) |
| | **Pattern Configuration** | Receives user-defined parameters (pattern type, scale, rotation, density, etc.). | JSON/YAML configuration, User Interface (Image2Crafts integration) |
| **Stage 2: Pattern Generation & Constraint** | **Algorithmic Modules** | Generates the raw, unconstrained pattern geometry (lines, curves, points) based on the configuration. | Python (Custom modules for each pattern type) |
| | **Computational Geometry Core** | **The critical component.** Performs the boolean intersection operation between the raw pattern and the loaded boundary shape. | Python (`Shapely`, `GEOS`) |
| **Stage 3: Output & Post-processing** | **Vector Simplification** | Reduces the complexity of the resulting geometry (e.g., removing redundant vertices) for cleaner CNC/laser toolpaths. | Python (`Shapely.simplify()`, `RDP algorithm`) |
| | **Vector Exporter** | Converts the final constrained geometry into industry-standard vector formats. | Python (`svgwrite`, `ezdxf`, `Shapely` to WKT/GeoJSON) |

### 2.2. Code Structure (High-Level)

The system should be structured as a Python package, `InfillGen`, with a clear module separation:

```
infill_gen/
├── __init__.py
├── core/
│   ├── geometry.py       # Boundary loading, clipping (Shapely wrapper)
│   └── output.py         # Vector export (SVG, DXF)
├── patterns/
│   ├── __init__.py
│   ├── geometric.py      # Islamic, Kaleidoscope, Escher-like
│   ├── tile_based.py     # Celtic Knotwork
│   ├── procedural.py     # Damascus, Voronoi
│   └── fractal.py        # L-Systems, Dragon Curves
├── cli.py                # Command-Line Interface for testing
└── config.yaml           # Default configuration and parameters
```

## 3. Algorithmic Modules and Selections

The pattern generation is divided into three primary modules, each leveraging different mathematical principles.

### 3.1. Geometric/Tile-Based Module (e.g., Islamic, Celtic)

This module is best suited for patterns based on a grid or a repeating unit.

| Pattern | Core Algorithm | Implementation Guide (Conceptual Snippet) |
| :--- | :--- | :--- |
| **Islamic Geometric** | **Grid Subdivision & Star Generation:** Start with a square/hexagonal grid. Use a function to calculate the vertices of the underlying star/rosette pattern based on the grid size and a division factor (e.g., 6-fold, 8-fold). | `def generate_islamic(bbox, scale, divisions):`<br>`  grid = create_grid(bbox, scale)`<br>`  raw_pattern = []`<br>`  for cell in grid:`<br>`    raw_pattern.extend(star_pattern(cell.center, divisions))` |
| **Celtic Knotwork** | **Tile-Based Pathfinding:** Use a modified maze-generation algorithm (e.g., Miner or Spiral) on a grid to determine the path of the knot. Replace grid segments with pre-defined vector tiles (e.g., straight, corner, over/under) for the final output. | `def generate_celtic(bbox, scale, worker_type):`<br>`  grid = create_grid(bbox, scale)`<br>`  path_matrix = maze_solver(grid, worker_type)`<br>`  raw_pattern = tile_renderer(path_matrix, tile_set)` |

### 3.2. Procedural/Noise Module (e.g., Damascus Steel)

This module generates patterns that simulate natural or organic textures.

| Pattern | Core Algorithm | Implementation Guide (Conceptual Snippet) |
| :--- | :--- | :--- |
| **Damascus Steel** | **Perlin/Simplex Noise + Vectorization:** Generate a 2D noise field. Apply a threshold or contour-finding algorithm (e.g., `skimage.measure.find_contours`) to convert the grayscale noise texture into a set of vector lines. The noise parameters (octaves, persistence) control the pattern's complexity. | `def generate_damascus(bbox, resolution, noise_params):`<br>`  noise_field = generate_perlin_noise(bbox, resolution, noise_params)`<br>`  contours = find_contours(noise_field, level=0.5)`<br>`  raw_pattern = [LineString(c) for c in contours]` |
| **Voronoi Diagram** | **Constrained Voronoi:** Generate a set of random or structured seed points within the boundary. Compute the Voronoi diagram. The resulting cells are naturally constrained by the boundary. | `def generate_voronoi(bbox, num_points):`<br>`  points = generate_random_points_in_polygon(bbox, num_points)`<br>`  voronoi_cells = compute_voronoi(points)`<br>`  raw_pattern = [cell.intersection(bbox) for cell in voronoi_cells]` |

## 4. Shape Boundary Detection and Constraint Handling

This is the most critical technical challenge, as it ensures the pattern is usable for CNC/laser applications. The solution relies on the **Computational Geometry Core** using the `Shapely` library (a Python wrapper for the robust GEOS library).

### 4.1. Boundary Input and Representation

The input shape (e.g., a knife handle) must be converted into a `Shapely` Polygon object.

```python
from shapely.geometry import Polygon, LineString, MultiLineString
from shapely.wkt import loads as wkt_load

# Example: Load boundary from a Well-Known Text (WKT) string
boundary_wkt = "POLYGON ((0 0, 100 0, 100 50, 0 50, 0 0))"
boundary_shape = wkt_load(boundary_wkt)

# In a real application, this would parse SVG/DXF data
# boundary_shape = parse_svg_path("M0,0 L100,0 L100,50 L0,50 Z")
```

### 4.2. Constraint Handling (Clipping)

The raw pattern geometry (a `MultiLineString` or `MultiPolygon`) is clipped against the boundary using the `intersection` method.

```python
def clip_pattern_to_boundary(raw_pattern, boundary_shape):
    """Clips the raw pattern geometry to the boundary shape."""
    
    # Ensure the pattern is a valid Shapely geometry collection
    if not isinstance(raw_pattern, (LineString, MultiLineString, Polygon)):
        # Convert list of geometries to a MultiLineString or MultiPolygon
        raw_pattern = MultiLineString(raw_pattern) 
        
    # Perform the boolean intersection
    constrained_pattern = raw_pattern.intersection(boundary_shape)
    
    # The result is the final, boundary-constrained vector geometry
    return constrained_pattern

# Example of usage:
# raw_celtic_lines = generate_celtic(...)
# final_vector_output = clip_pattern_to_boundary(raw_celtic_lines, boundary_shape)
```

## 5. Implementation Phases and Roadmap

The development should follow an agile, phase-based approach, prioritizing the core geometry engine before implementing the diverse pattern modules.

| Phase ID | Title | Key Deliverables | Required Capabilities |
| :--- | :--- | :--- | :--- |
| **Phase 1** | **Core Geometry Engine (MVP)** | Robust `Shapely` wrapper for boundary loading and clipping. SVG/DXF input/output functions. CLI for testing. | Computational Geometry, Vector I/O |
| **Phase 2** | **Tile-Based Module (Celtic/Islamic)** | Implementation of the Celtic Knot and Islamic Geometric pattern generators. Integration with the Core Geometry Engine for boundary clipping. | Algorithm Implementation, Tile-Based Logic |
| **Phase 3** | **Procedural Module (Damascus/Voronoi)** | Implementation of the Damascus (Noise + Contour) and Voronoi generators. Focus on the vectorization step for the Damascus pattern. | Noise Generation, Image Processing (Contouring) |
| **Phase 4** | **Advanced Modules & Refinement** | Implementation of L-Systems (Fractals) and Escher-like tessellations. Vector simplification and optimization for CNC toolpaths. | Advanced Algorithms, Performance Tuning |
| **Phase 5** | **Image2Crafts Integration** | API exposure (e.g., a simple Flask/FastAPI wrapper) and documentation for seamless integration into the Image2Crafts platform. | API Development, Documentation |

## 6. Integration Strategy for Image2Crafts

The pattern generation system, once developed, should be integrated into Image2Crafts as a microservice or a Python library.

### 6.1. Microservice Approach (Recommended)

1.  **API Wrapper:** Expose the `InfillGen` functionality via a lightweight REST API (e.g., using **FastAPI**).
2.  **Endpoint:** A single primary endpoint, `/generate_infill`, should accept a JSON payload.
3.  **Payload Structure:**
    ```json
    {
      "boundary_svg": "<svg path data or WKT string>",
      "pattern_type": "celtic_knot",
      "parameters": {
        "scale": 10,
        "worker_type": "spiral",
        "seed": 42
      },
      "output_format": "svg"
    }
    ```
4.  **Image2Crafts Interaction:** Image2Crafts would handle the user interface for defining the boundary shape and pattern parameters, then call this API to receive the final, constrained vector output for display and further processing (e.g., toolpath generation).

### 6.2. Boundary Detection from Image2Crafts

Image2Crafts' existing functionality for image analysis can be leveraged to define the boundary shape:

1.  **Image Input:** User uploads an image (e.g., a photo of a knife handle).
2.  **Vectorwitch Analysis:** Image2Crafts uses its vectorization tools (like Vectorwitch) to convert the object's outline into a clean vector path (SVG or DXF).
3.  **Boundary Extraction:** This vector path is passed to the `InfillGen` system as the `boundary_svg` input, ensuring that the infill is perfectly aligned with the object's outline.

This strategy ensures a clean separation of the boundary detection (Image2Crafts) and the infill generation (the new system), leading to a robust and maintainable architecture.
