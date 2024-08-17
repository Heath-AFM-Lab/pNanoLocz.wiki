# DepthControlManager Class Documentation

The `DepthControlManager` class manages the depth control settings for media frames, including the calculation and retrieval of various depth-related metrics such as minimum and maximum values. It provides functionality for different depth control types and handles data related to frame depths and histograms.

## Overview

The `DepthControlManager` class is a PyQt-based QObject designed to manage depth control operations. It allows setting different types of depth control, loading depth control data, and retrieving or updating depth-related metrics.

## Signals

- **`update_widgets`**: Emitted when widget updates are needed.
- **`request_current_min_max_values`**: Emitted to request the current minimum and maximum values from the user.

## Attributes

- **`depth_control_type`**: The current type of depth control, chosen from predefined options.
- **`frame_depth_metadata_dict`**: A dictionary storing depth metadata for each frame.
- **`manual_min`**: The manually set minimum value for depth control.
- **`manual_max`**: The manually set maximum value for depth control.

## Methods

### Initialization

- **`__init__()`**: 
  - Initializes a new instance of `DepthControlManager`.
  - Sets the default depth control type and initializes attributes.

### Depth Control Type

- **`set_depth_control_type(name: str)`**: 
  - Sets the depth control type.
  - Emits `request_current_min_max_values` if the new type requires it.
  - Emits `update_widgets` to refresh the related UI components.

### Data Loading

- **`load_depth_control_data(frames: np.ndarray, frame_metadata: dict)`**: 
  - Loads and processes depth control data for frames.
  - Calculates min and max values for frames, outliers, and histograms (though histogram calculation is not yet implemented).
  - Stores the calculated values in `frame_depth_metadata_dict`.

### Depth Retrieval

- **`get_min_max_depths_per_frame(frame_no: int) -> Tuple[float, float]`**: 
  - Retrieves the minimum and maximum depth values for a specific frame based on the current depth control type.
  - Supports retrieval for frame, histogram, outlier, or manual depth control types.
  - Raises `ValueError` for unknown depth control types.

### Manual Control

- **`set_min_max_manual_values(min_value: float, max_value: float)`**: 
  - Sets manual minimum and maximum values for depth control.
  - Emits `update_widgets` to refresh the related UI components.

### Internal Calculations

- **`_calculate_outlier_bounds(frame: np.ndarray, min, max) -> Tuple[float, float]`**: 
  - Calculates the bounds for outlier values in a frame using mean and standard deviation.
  - Ensures bounds are within the provided min and max values.
  - Prints warnings if NaN or infinite values are detected in the frame.

- **`_calculate_histogram_bounds(frame: np.ndarray) -> Tuple[float, float]`**: 
  - Placeholder method for calculating histogram bounds (currently not implemented).
  - Returns default values (0.0, 0.0).

### Reset

- **`reset()`**: 
  - Resets the depth metadata dictionary to an empty state.
