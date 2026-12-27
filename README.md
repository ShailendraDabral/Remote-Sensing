# Remote Sensing & Earth Observation

Research code and manuscripts applying machine learning and structure-preserving architectures to satellite Earth observation.

## Featured Work: GeoHam (*IEEE GRSL*, 2026)

**GeoHam: Symplectic-Regularized Feature Evolution for Efficient Remote Sensing Change Detection**  
*Shailendra Dabral, Unmesh Khati, Yash Raj* — **IEEE Geoscience and Remote Sensing Letters (GRSL)**, vol. 23, pp. 6019005, 2026.  
[DOI: 10.1109/LGRS.2026.3728830](https://doi.org/10.1109/LGRS.2026.3728830)

![GeoHam Architecture](GeoHAM/GeoHAM-Architecture.png)

### Contents (`GeoHAM/`)
- `geoham_model.py` — PyTorch implementation (EfficientNet-B2 backbone, multiscale Störmer–Verlet symplectic feature evolution, FPN fusion decoder, Focal/Dice + topological persistence + energy conservation losses, EMA, TTA)
- `geoham-manuscript.pdf` — Manuscript PDF (see `GeoHAM/README.md` for citation & copyright details)
- `GeoHAM-Architecture.png` — Architecture overview diagram
