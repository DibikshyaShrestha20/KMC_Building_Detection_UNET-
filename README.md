# Building Detection in Dense Urban Areas of Kathmandu Metropolitan City

Building footprint extraction from high-resolution drone orthophotos of Kathmandu Metropolitan City (KMC) using a 3-class U-Net++ model with an EfficientNet-B4 encoder.

## Data

All input data were provided by **Kathmandu Metropolitan City**.

| Data | Description |
|------|-------------|
| Orthophoto | KMC drone orthophoto, 0.15 m resolution, 4 bands (RGB used), 66,567 x 56,659 px, EPSG:32645 (WGS 84 / UTM 45N) |
| Ward boundaries | 32 ward boundaries of KMC (`ward_no` field) |
| Building footprints | 104,411 digitized building polygons, used as ground truth |

The data are owned by KMC and are **not included** in this repository.

## Method

### 1. Label preparation (3 classes)

Each digitized building is split into two parts:

| Class | Value | Description |
|-------|-------|-------------|
| Background | 0 | Everything that is not a building |
| Building interior | 1 | The building shrunk inward by 0.45 m |
| Building edge | 2 | A 0.45 m band along the building outline |

### 2. Ward-wise data split

Wards are split into training, validation and test sets.

| Split | Wards |
|-------|-------|
| Training | 16, 18, 6, 13, 5, 19, 7, 10 |
| Validation | 17, 3 |
| Test | 22, 27, 4, 14 |

### 3. Tile generation

- The orthophoto is clipped and masked to each ward.
- Tiles of 512 x 512 px are created with a stride of 256 px (50% overlap) using `geoai.export_geotiff_tiles`.
- Tiles with less than 50% valid image data are removed. Pixels outside the ward are set to 255 and ignored during training.

### 4. Model training

| Parameter | Value |
|-----------|-------|
| Architecture | U-Net++ |
| Encoder | EfficientNet-B4 (ImageNet pre-trained) |
| Input | 3 bands (RGB), 512 x 512 px |
| Classes | 3 (background, interior, edge) |
| Class weights | 1.0, 1.0, 3.0 (edges weighted higher) |
| Batch size | 4 |
| Learning rate | 0.001 |
| Epochs | up to 30, with early stopping (patience 7) |
| Validation split | 15% of training tiles |

### 5. Prediction and post-processing

Each ward is predicted in overlapping chunks (128 px overlap). The prediction is then turned into building polygons by regularization.

The post-processing settings were tuned on the validation wards (17 and 3) with a grid search over 21 combinations:

| Setting | Final value |
|---------|-------------|
| Seed size (`seed_px`) | 120 |
| Erosion | 2 |
| Smoothing | 2.0 |
| Minimum building area | 15 m² |

Tuning raised the building-level F1 on the validation chunks from 0.745 to 0.765. A minimum area of 20 m² scored slightly higher, but 15 m² was kept so that small houses are not removed.

### 6. Evaluation

The model is evaluated at two levels:

- **Pixel level:** IoU, F1, precision and recall for the building area
- **Building level:** each predicted building is matched to a digitized building if their IoU is at least 0.5. Precision, recall and F1 are calculated from the number of matched buildings.

## Requirements

- Python 3.10+
- [geoai](https://github.com/opengeos/geoai) 0.40.1
- PyTorch 2.x (CUDA GPU recommended)
- geopandas, shapely, rasterio
- numpy, pandas, scipy, scikit-image
- matplotlib

## Limitations

- Attached houses with no visible boundary on the roof can still be merged into one building.
- Only RGB bands are used. Height data (such as a DSM) would help separate buildings of different heights.
- The ground truth is manually digitized, so errors in the digitized data also affect the scores.

## Acknowledgements

- Orthophoto, ward boundaries and building footprints: **Kathmandu Metropolitan City**
- Model training and tiling: [geoai](https://github.com/opengeos/geoai) package
- Model architectures: [segmentation_models.pytorch](https://github.com/qubvel-org/segmentation_models.pytorch)

## Author

Dibikshya Shrestha
GIS Engineer, Kathmandu Metropolitan City
