# Geospatial Analysis of Marine Aquaculture Suitability on the US West Coast

## Overview

This repository contains a geospatial analysis identifying optimal Exclusive Economic Zones (EEZs) on the US West Coast for developing marine aquaculture operations. The analysis evaluates suitability for two species: Pacific oysters (*Crassostrea gigas*) and giant kelp (*Macrocystis pyrifera*) based on sea surface temperature and ocean depth requirements.

The project combines oceanographic data with bathymetric information to determine which coastal regions meet the environmental conditions necessary for sustainable aquaculture development. A focused case study examines the San Francisco Bay Area, where the analysis reveals both opportunities for integrated multi-species operations and potential for expanding existing aquaculture industries.

## Repository Contents

```
├── README.md                          # This file
├── aquaculture_analysis.qmd          # Main Quarto analysis document
├── data/
│   ├── wc_regions_clean.shp          # West Coast EEZ shapefile
│   ├── wc_regions_clean.shx
│   ├── wc_regions_clean.dbf
│   ├── wc_regions_clean.prj
│   ├── depth.tif                      # GEBCO bathymetry raster (2022)
│   ├── average_annual_sst_2008.tif   # Sea Surface Temperature (2008-2012)
│   ├── average_annual_sst_2009.tif
│   ├── average_annual_sst_2010.tif
│   ├── average_annual_sst_2011.tif
│   └── average_annual_sst_2012.tif
└── .gitignore                         # Excludes large data files from version control
```

## Key Findings

- **Pacific Oysters**: Demonstrate broad geographic suitability (SST: 11-30°C, Depth: 0-70m) across multiple West Coast EEZs, with northern California showing particularly high potential
- **Giant Kelp**: Show more restricted suitable habitat due to cooler water preferences (SST: 8-20°C, Depth: 4-30m), concentrated in northern coastal regions
- **Bay Area Potential**: The San Francisco Bay Area, particularly Tomales Bay, shows significant suitability for both species with existing oyster farming operations and untapped kelp cultivation potential
- **Integrated Operations**: Areas suitable for both species could support polyculture aquaculture systems, potentially enhancing ecosystem services and sustainability

## Data Access

All data files are housed in the `data/` directory. The analysis uses publicly available datasets:

- **Exclusive Economic Zones**: Downloaded from [Marineregions.org](https://www.marineregions.org/)
- **Bathymetry**: GEBCO_2022 Grid ([doi:10.5285/e0f0bb80-ab44-2739-e053-6c86abc0289c](https://doi.org/10.5285/e0f0bb80-ab44-2739-e053-6c86abc0289c))
- **Sea Surface Temperature**: NOAA's 5km Daily Global Satellite Sea Surface Temperature Anomaly v3.1

**Note**: Data files are included in this repository for reproducibility. Large raster files (`.tif`) are tracked via `.gitignore` to prevent pushing unnecessary data to remote repositories. To re-download data, reference the source links above.

## How to Use This Repository

### Requirements
- R (version 4.0 or later)
- RStudio or Quarto CLI
- R packages: `terra`, `sf`, `tidyverse`, `tmap`, `kableExtra`, `here`

### Running the Analysis

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd aquaculture_analysis
   ```

2. **Install dependencies** (if needed):
   ```r
   install.packages(c("terra", "sf", "tidyverse", "tmap", "kableExtra", "here"))
   ```

3. **Render the analysis**:
   ```bash
   quarto render aquaculture_analysis.qmd --to pdf
   ```

4. **View the output**: The rendered PDF will contain all maps, tables, and analysis results.

## Methodology

This analysis:
1. **Combines vector and raster data** representing EEZ boundaries, ocean depth, and sea surface temperature
2. **Resamples and aligns rasters** to ensure compatible resolutions and extents
3. **Reclassifies environmental data** into binary suitability maps for each species
4. **Applies map algebra** to identify locations meeting both temperature and depth requirements
5. **Calculates suitable area** by EEZ region using zonal statistics
6. **Creates visualizations** comparing species suitability and identifying opportunities for integrated aquaculture

The analysis uses a generalized function approach, allowing straightforward evaluation of additional species by specifying their environmental requirements.

## Authors

Jackson Coldiron
Master of Environmental Data Science Program  
University of California, Santa Barbara

## References

GEBCO Compilation Group (2022). GEBCO_2022 Grid. *British Oceanographic Data Centre, National Oceanography Centre, University of Southampton*. https://doi.org/10.5285/e0f0bb80-ab44-2739-e053-6c86abc0289c

Gentry, R. R., Froehlich, H. E., Grimm, D., Kareiva, P., Parke, M., Rust, M., Gaines, S. D., & Halpern, B. S. (2017). Mapping the global potential for marine aquaculture. *Nature Ecology & Evolution*, 1, 1317–1324.

Hall, S. J., Delaporte, A., Phillips, M. J., Beveridge, M., & O'Keefe, M. (2011). *Blue Frontiers: Managing the Environmental Costs of Aquaculture*. The WorldFish Center.

Marineregions.org. (2023). Exclusive Economic Zones. Retrieved from https://www.marineregions.org/

NOAA National Centers for Environmental Information. (2023). Average Annual Sea Surface Temperature. *5km Daily Global Satellite Sea Surface Temperature Anomaly v3.1*. Retrieved from https://www.ncei.noaa.gov/

## Acknowledgements

This analysis was completed as part of the EDS 223: Geospatial Analysis coursework at UC Santa Barbara's Master of Environmental Data Science Program. Special thanks to Annie Adams for guidance on spatial analysis methods and aquaculture applications.
