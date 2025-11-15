# Agent Session History

This file documents significant changes and improvements made to the blazor-pano-viewer project through AI agent sessions.

## Project Overview

blazor-pano-viewer is a 360-degree panoramic image viewer component for Blazor Server applications. It leverages Three.js for WebGL-based rendering and provides interactive points of interest (POI) functionality.

## Initial Implementation (May 2022)

### Core Features Implemented

**Panorama Viewer Component**
- Created reusable Blazor component (`PanoramaViewer.razor`) with generic type support for Points of Interest
- Implemented Three.js integration via JavaScript interop for WebGL rendering
- Built spherical geometry rendering with inverted sphere to view panoramic images from inside
- Camera system with perspective projection and configurable field of view (15-75 degrees)

**Interactive Controls**
- Mouse drag navigation for panning around the panorama (lat/lng based positioning)
- Mouse wheel zoom with constrained FOV limits
- Dynamic sensitivity adjustment based on current zoom level
- Canvas event handling with proper boundary detection

**Points of Interest (POI) System**
- Generic POI support through `IPointOfInterest` interface
- Interactive POI creation via double-click on panorama
- POI selection and deselection through click events
- POI removal via double-click on existing points
- Visual feedback with size changes on hover/select states
- Raycasting for accurate POI interaction detection

**Component Parameters**
- `Panorama`: IPanorama object with data URI for image loading
- `PointsOfInterest`: BindingList with automatic change detection
- `AllowPoiSelect`: Toggle POI selection capability
- `AllowPoiCreate`: Toggle POI creation capability
- `AllowPoiRemove`: Toggle POI removal capability

**Event Callbacks**
- `HoveredIdxCallback`: Triggered on POI hover state changes
- `SelectedIdxCallback`: Triggered on POI selection changes
- `PoiCreateCallback`: Triggered when new POI is created
- `PoiRemoveCallback`: Triggered when POI is removed

**Public Methods**
- `CreatePoi(TPointOfInterest poi)`: Programmatically add POI
- `RemovePoi(int index)`: Programmatically remove POI by index
- `RefreshPois(List<TPointOfInterest> pois)`: Synchronize POI collection

### Bug Fixes

**Mouse Wheel Event Constraints**
- Fixed mouse wheel event to only trigger when cursor is over the canvas
- Prevented unintended zoom when scrolling page content outside viewer
- Added proper event target validation

**POI Orientation Correction**
- Fixed POI positioning to correctly align with sphere coordinates
- Corrected raycaster intersection calculations for accurate POI placement
- Resolved visual offset issues in POI rendering

### Demo Application

**Sample Implementation**
- Created demo Blazor Server app showcasing viewer capabilities
- Implemented multi-panorama navigation (6 sample images)
- Interactive POI management with random descriptions
- Previous/Next navigation between panoramas
- POI hover and selection state display

### Technical Architecture

**Build System**
- Snowpack for JavaScript module bundling
- BuildBundlerMinifier for asset optimization
- Pre-build npm script integration in .csproj
- Cross-origin texture loading support

**Dependencies**
- Three.js (v0.140.0) for 3D rendering
- .NET 6.0 / Blazor Server
- Microsoft.AspNetCore.Components.Web

**Asset Management**
- Embedded disc.png sprite for POI markers
- Content files properly configured for RCL (Razor Class Library)
- wwwroot folder structure for static assets

### Project Structure
```
PanoramaViewer/              # Component library
├── JS/
│   ├── index.js            # Module entry point
│   └── panorama-viewer.js  # Core Three.js implementation
├── Models/
│   ├── IPanorama.cs        # Panorama interface
│   └── IPointOfInterest.cs # POI interface
├── Assets/
│   └── disc.png            # POI marker sprite
└── PanoramaViewer.razor    # Main component

PanoramaViewer.Demo/         # Demo application
├── Models/
│   ├── Panorama.cs         # Sample panorama model
│   └── PointOfInterest.cs  # Sample POI model
├── Pages/
│   ├── Index.razor         # Demo page markup
│   └── Index.razor.cs      # Demo page logic
└── wwwroot/
    └── pano-images/        # 6 sample panoramic images
```

---

*This file is maintained by AI agents working on the blazor-pano-viewer project. Each session documents meaningful changes, features, and architectural decisions.*
