# NIWA Data Converter - Implementation Instructions

## Overview
Create a Python tool to convert NIWA (National Institute of Water and Atmospheric Research - New Zealand) solar irradiation data into a normalized format. This is the first provider in a multi-provider architecture that will later include NASA POWER, NREL NSRDB, and PVGIS.

## Project Structure
```
irradiation-data-conversion/
├── src/
│   ├── __init__.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── normalized.py          # Normalized data schema (Pydantic models)
│   ├── providers/
│   │   ├── __init__.py
│   │   ├── base.py                # Abstract base provider class
│   │   ├── niwa.py                # NIWA SolarView converter
│   │   ├── nasa_power.py          # Stub for NASA POWER (future)
│   │   ├── nrel_nsrdb.py          # Stub for NREL NSRDB (future)
│   │   └── pvgis.py               # Stub for PVGIS (future)
│   ├── utils/
│   │   ├── __init__.py
│   │   └── units.py               # Unit conversion utilities
│   └── converter.py               # Main converter interface
├── tests/
│   ├── __init__.py
│   ├── test_niwa.py
│   └── fixtures/
│       └── niwa_sample.json       # Sample NIWA API response
├── examples/
│   └── convert_niwa.py            # Usage example
├── pyproject.toml
└── README.md
```

## Normalized Data Schema

Design the normalized schema to accommodate all providers with these fields:

```python
from pydantic import BaseModel
from datetime import datetime
from typing import Optional, List
from enum import Enum

class TemporalResolution(str, Enum):
    MINUTE_5 = "5min"
    MINUTE_30 = "30min"
    HOURLY = "hourly"
    DAILY = "daily"
    MONTHLY = "monthly"
    ANNUAL = "annual"

class Location(BaseModel):
    latitude: float
    longitude: float
    altitude_m: Optional[float] = None
    timezone: Optional[str] = None
    name: Optional[str] = None

class IrradianceData(BaseModel):
    """Single irradiance measurement/estimate"""
    timestamp: datetime
    ghi_wh_m2: Optional[float] = None        # Global Horizontal Irradiance (Wh/m²)
    dni_wh_m2: Optional[float] = None        # Direct Normal Irradiance (Wh/m²)
    dhi_wh_m2: Optional[float] = None        # Diffuse Horizontal Irradiance (Wh/m²)
    gti_wh_m2: Optional[float] = None        # Global Tilted Irradiance (Wh/m²)
    temperature_c: Optional[float] = None    # Ambient temperature (°C)
    wind_speed_m_s: Optional[float] = None   # Wind speed (m/s)
    humidity_percent: Optional[float] = None # Relative humidity (%)
    cloud_cover_percent: Optional[float] = None
    albedo: Optional[float] = None

class PanelConfiguration(BaseModel):
    """Solar panel orientation configuration"""
    tilt_deg: float                          # Panel tilt angle (0=horizontal, 90=vertical)
    azimuth_deg: float                       # Panel azimuth (0=North, 90=East, 180=South, 270=West)
    tracking: Optional[str] = None           # "fixed", "single_axis", "dual_axis"

class ProviderMetadata(BaseModel):
    """Source provider information"""
    provider_name: str                       # "niwa", "nasa_power", "nrel_nsrdb", "pvgis"
    provider_version: Optional[str] = None
    data_source: Optional[str] = None        # e.g., "satellite", "ground_station", "modeled"
    retrieval_timestamp: datetime
    raw_response: Optional[dict] = None      # Original provider response (optional)

class NormalizedIrradiationData(BaseModel):
    """Main normalized data container"""
    location: Location
    temporal_resolution: TemporalResolution
    panel_config: Optional[PanelConfiguration] = None
    data_start: datetime
    data_end: datetime
    measurements: List[IrradianceData]
    annual_totals: Optional[dict] = None     # Annual summary statistics
    monthly_totals: Optional[List[dict]] = None
    metadata: ProviderMetadata
```

## NIWA SolarView Data Format

NIWA SolarView API returns data like this (based on their API docs):

**Request:** POST to `/solarview/generate`
- Parameters: latitude, longitude, panel tilt, panel azimuth

**Response fields to handle:**
- Monthly irradiation values (kWh/m²)
- Annual total
- Horizon shading effects
- Panel orientation adjustments

Map NIWA fields to normalized schema:
- NIWA "direct irradiance" → `dni_wh_m2`
- NIWA "indirect irradiance" → `dhi_wh_m2`
- NIWA "total irradiance" → `ghi_wh_m2` or `gti_wh_m2` (if panel-adjusted)

## Base Provider Interface

```python
from abc import ABC, abstractmethod
from typing import Union, BinaryIO
import pandas as pd

class BaseProvider(ABC):
    """Abstract base class for all data providers"""

    provider_name: str

    @abstractmethod
    def convert_from_json(self, data: dict) -> NormalizedIrradiationData:
        """Convert provider JSON response to normalized format"""
        pass

    @abstractmethod
    def convert_from_csv(self, file: Union[str, BinaryIO]) -> NormalizedIrradiationData:
        """Convert provider CSV file to normalized format"""
        pass

    def to_dataframe(self, normalized: NormalizedIrradiationData) -> pd.DataFrame:
        """Convert normalized data to pandas DataFrame"""
        pass

    def to_csv(self, normalized: NormalizedIrradiationData, path: str) -> None:
        """Export normalized data to CSV"""
        pass

    def to_json(self, normalized: NormalizedIrradiationData) -> str:
        """Export normalized data to JSON"""
        pass
```

## NIWA Converter Implementation

Implement `NIWAProvider` class that:
1. Accepts NIWA SolarView API JSON responses
2. Handles NIWA's monthly data format
3. Converts units (kWh/m² to Wh/m² where needed)
4. Maps NIWA-specific fields to normalized schema
5. Preserves raw response in metadata for traceability

## Provider Stubs

Create stub implementations for future providers:

```python
class NASAPowerProvider(BaseProvider):
    """NASA POWER API - https://power.larc.nasa.gov/docs/services/api/"""
    provider_name = "nasa_power"
    # Provides: GHI, DNI, DHI, temperature, humidity, wind
    # Resolution: hourly, daily, monthly, annual
    # Coverage: Global

class NRELNSRDBProvider(BaseProvider):
    """NREL NSRDB - https://developer.nrel.gov/docs/solar/nsrdb/"""
    provider_name = "nrel_nsrdb"
    # Provides: GHI, DNI, DHI + meteorological data
    # Resolution: 5-min, 30-min
    # Coverage: Americas

class PVGISProvider(BaseProvider):
    """EU PVGIS - https://re.jrc.ec.europa.eu/pvg_tools/en/"""
    provider_name = "pvgis"
    # Provides: GHI, DNI, DHI, GTI, temperature
    # Resolution: hourly, daily, monthly
    # Coverage: Europe, Africa, Asia
```

## Main Converter Interface

```python
class IrradiationConverter:
    """Main interface for converting irradiation data"""

    providers = {
        "niwa": NIWAProvider,
        "nasa_power": NASAPowerProvider,
        "nrel_nsrdb": NRELNSRDBProvider,
        "pvgis": PVGISProvider,
    }

    @classmethod
    def from_json(cls, provider: str, data: dict) -> NormalizedIrradiationData:
        """Convert JSON data from specified provider"""
        pass

    @classmethod
    def from_csv(cls, provider: str, file_path: str) -> NormalizedIrradiationData:
        """Convert CSV file from specified provider"""
        pass

    @classmethod
    def from_file(cls, provider: str, file_path: str) -> NormalizedIrradiationData:
        """Auto-detect format and convert"""
        pass
```

## Dependencies (pyproject.toml)

```toml
[project]
name = "irradiation-data-conversion"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "pydantic>=2.0",
    "pandas>=2.0",
    "requests>=2.28",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "pytest-cov",
    "ruff",
    "mypy",
]
```

## Testing Requirements

1. Create sample NIWA response fixtures
2. Test conversion accuracy
3. Test unit conversions
4. Test edge cases (missing fields, null values)
5. Validate output schema

## Usage Example

```python
from irradiation_converter import IrradiationConverter

# From NIWA API response
niwa_response = {...}  # JSON from NIWA SolarView API
normalized = IrradiationConverter.from_json("niwa", niwa_response)

# Export to different formats
df = normalized.to_dataframe()
normalized.to_csv("output.csv")
json_str = normalized.to_json()

# Access data
print(f"Location: {normalized.location.latitude}, {normalized.location.longitude}")
print(f"Annual GHI: {normalized.annual_totals['ghi_kwh_m2']} kWh/m²")
for month in normalized.monthly_totals:
    print(f"{month['month']}: {month['ghi_kwh_m2']} kWh/m²")
```

## Key Design Principles

1. **Provider-agnostic normalized format** - All providers convert to same schema
2. **Preserve source data** - Keep raw response in metadata
3. **Type safety** - Use Pydantic for validation
4. **Extensible** - Easy to add new providers
5. **Multiple export formats** - JSON, CSV, DataFrame
6. **Unit standardization** - All irradiance in Wh/m², temperature in °C, wind in m/s
