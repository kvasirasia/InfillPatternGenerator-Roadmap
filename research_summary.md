# Research Summary: Open-Source Decorative Infill Pattern Generation

This document summarizes the initial research into open-source approaches for generating decorative infill patterns within predefined shapes, a critical step for developing a comprehensive pattern generation system for CNC/laser applications.

## 1. Open-Source Pattern Generation Algorithms and Libraries

| Pattern Type | Core Algorithm/Approach | Open-Source Implementation/Tool | Key Takeaways for Roadmap |
| :--- | :--- | :--- | :--- |
| **Islamic Geometric Patterns** | Geometric construction based on compass and ruler principles (Girih tiles, star/rosette patterns). Relies on precise angular and distance relationships. | `TheBeachLab/islamic-geometry` (Conceptual/Workshop), Taprats (Java), Arabeske (Java), QFI Tilemaker (Web) | Focus on computational geometry libraries (e.g., `shapely`, `numpy`) for precise construction. The patterns are inherently tileable and can be generated on a grid or by subdivision. |
| **Celtic Knotwork** | Grid-based system using a set of predefined tiles/characters to represent knot segments (straight, twisted, over/under). Uses a "miner" algorithm (e.g., Maze, Spiral) to determine the path. | `MrBenGriffin/Knot` (Python) | A tile-based approach is highly suitable. The challenge is adapting the grid-based output to a non-rectangular boundary and ensuring smooth vector output for CNC. |
| **Kaleidoscope Mosaics** | Transformation-based generation using symmetry operations (reflection, rotation) on a base unit (often a triangle or wedge). | `onojk/kaleidoscope-generator` (Python) | Simple to implement using geometric transformations. The base unit can be a simple shape or a complex pattern, offering high variability. |
| **Damascus Knife Patterns** | Procedural texture generation, often using noise functions (e.g., Perlin, Simplex) or reaction-diffusion systems to simulate the layered, folded steel structure. | Thor II (Proprietary/Older), Blender/Substance (Procedural Textures) | The output is primarily a raster texture. For CNC/laser, this needs to be converted to vector paths (e.g., contour lines) which presents a challenge for vectorization. |
| **Escher-like Tessellations** | Algorithmic morphing of a base polygon (e.g., a square or triangle) while maintaining tiling properties. Often involves Delaunay triangulation or hyperbolic geometry. | Academic papers (e.g., Lee 2015, Ouyang 2022) | Requires a robust computational geometry framework to handle complex shape transformations and ensure no gaps or overlaps. |
| **Viking Runes/Dragons** | Primarily a design and placement problem. Runes are a simple alphabet. Dragons are complex curves/interlacing patterns, similar to Celtic knots but with more organic shapes. | N/A (No dedicated open-source generator found) | Can be approached by adapting the Celtic knot algorithm for organic curves or by using L-Systems for fractal-like dragon curves. |

## 2. Boundary-Constrained Filling Techniques

The challenge is to fill an arbitrary, non-rectangular shape (the "boundary") with a pattern that is typically generated on an infinite or rectangular plane.

| Technique | Description | Relevance to Project | Open-Source Tool/Library |
| :--- | :--- | :--- | :--- |
| **Computational Geometry** | Using libraries to perform boolean operations (intersection, difference) between the pattern geometry and the boundary geometry. | **High.** This is the most direct method for vector output (CNC/laser). The pattern is generated, and then clipped to the boundary. | `Shapely` (Python), `libigl` (C++), `geometry3Sharp` (C#) |
| **Tessellation/Gridding** | Generating the pattern on a grid that covers the boundary, and then only keeping the parts of the pattern that fall within the boundary. | **High.** Especially relevant for tile-based patterns (Celtic, Islamic). Requires a robust "point-in-polygon" test. | `tesspy` (Python for geographical tessellation), `scipy.spatial.Delaunay` |
| **Boundary/Flood Fill** | Traditional raster-based algorithms that start from a seed point and fill connected pixels until a boundary is reached. | **Low.** Not ideal for direct vector output, but useful for initial visualization or for defining the area to be filled in a raster-to-vector pipeline. | Standard graphics libraries (e.g., OpenCV, PIL) |

## 3. Mathematical Approaches

The research confirms that the patterns are deeply rooted in mathematics:

*   **Tessellations/Tilings:** Fundamental to Islamic and Escher-like patterns.
*   **L-Systems (Lindenmayer Systems):** Mentioned in the context of fractals (Dragon Curve) and highly relevant for generating complex, self-similar curves like those in dragon/organic interlacing patterns.
*   **Voronoi Diagrams:** Not explicitly found for decorative infill, but a powerful tool for generating organic, cell-like patterns that can be constrained by a boundary.
*   **Noise Functions:** Essential for procedural textures like Damascus steel.

## 4. Existing Tools and Implementations

The existing tools are often specialized (e.g., for 3D printing infill, which is structural, not decorative) or focused on a single pattern type. The key gap is a unified, open-source system that can handle multiple decorative pattern types and, crucially, constrain them to arbitrary vector shapes for CNC/laser output.

## 5. Academic Papers

The academic search confirmed the use of algorithms for Escher-like tessellations and the mathematical basis for Islamic geometric patterns, providing a strong theoretical foundation for the proposed system.

## Conclusion

The research provides a solid foundation for the development roadmap. The system should be built around a **Computational Geometry Core** (using a library like `Shapely` or a custom C++ binding for performance) to handle boundary constraints and vector output. The pattern generation will be modular, with distinct algorithms for each pattern type:

*   **Geometric/Tile-Based Module:** For Islamic and Celtic patterns.
*   **Procedural/Noise Module:** For Damascus and other texture-based patterns (requiring a vectorization step).
*   **L-System/Fractal Module:** For organic and self-similar patterns (e.g., Dragon Curves, Viking interlacing).

The next phase is to structure these findings into a formal development roadmap.
