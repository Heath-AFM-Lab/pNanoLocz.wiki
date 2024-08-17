# MediaStorage Class Documentation

The `MediaStorage` class is designed to manage and store media data such as images and related metadata. It provides functionality for loading, managing, and retrieving media data for individual files or folders of files.

## Overview

The `MediaStorage` class handles various tasks related to the storage and manipulation of media files. It can load data from both single files and entire folders, calculate metadata, and provide several methods to retrieve specific data, such as frame dimensions or pixel scaling factors.

## Attributes

- **`file_path`**: The path to the file or folder.
- **`file_ext`**: The file extension of the media.
- **`file_metadata`**: Metadata associated with the file(s), stored as a dictionary.
- **`image_data`**: Image data stored as a NumPy array.
- **`image_metadata`**: Metadata associated with each frame of the image data, stored as a dictionary.
- **`contained_in_folder`**: A boolean indicating whether the media is contained in a folder.

## Methods

### Initialization

- **`__init__()`**: Initializes a new instance of `MediaStorage`. All attributes are initially set to `None`.

### Data Loading

- **`load_new_file_data(file_path: str, file_ext: str, frames: np.ndarray | list | tuple, file_metadata: list, channels: list)`**: 
  - Loads new file data into the manager, resetting any previous data.
  - Validates and processes the input frames and metadata, storing them in the class.
  - Automatically expands 2D frames to 3D arrays to standardise handling.
  - Raises `ValueError` if input validation fails.

- **`load_new_folder_data(folder_path: str, dominant_file_ext: str, frames: np.ndarray | list | tuple, folder_metadata: list, channels: list)`**: 
  - Loads new folder data into the manager, resetting any previous data.
  - Handles inconsistency warnings and prompts the user if metadata across files in the folder is inconsistent.
  - Similar to `load_new_file_data` but designed for handling multiple files within a folder.

### Metadata Management

- **`set_image_data(image_data: np.ndarray)`**: 
  - Sets the `image_data` attribute and recalculates the related metadata.

- **`_calculate_new_image_metadata(frames: np.ndarray)`**: 
  - Recalculates the maximum and minimum pixel values for each frame in `image_data`.

- **`_filter_arrays_by_common_shape(arrays: list of np.ndarray, metadata: list of dict) -> tuple`**: 
  - Filters a list of 2D NumPy arrays, keeping only those with the most common shape.
  - Returns the filtered arrays, corresponding metadata, and indices of removed arrays.

- **`_calculate_scale_bar(frame: np.ndarray, pix_to_nm_scaling_factor: float) -> tuple[int, int]`**: 
  - Calculates the scale bar for a given frame and scaling factor.
  - Returns the calculated nice value (nm) and corresponding pixel length.

- **`_round_to_nice_number(value: float) -> int`**: 
  - Rounds a value to a "nice" number based on predefined thresholds (e.g., to nearest 5, 50, etc.).
  - Recursively handles values greater than 1000.

### Data Retrieval

- **`get_file_path() -> str`**: 
  - Returns the file path.

- **`get_frames_amount() -> int`**: 
  - Returns the number of frames.

- **`get_initial_x_range() -> float`**: 
  - Returns the initial X range in nanometres of the first frame.

- **`get_fps_speed() -> float`**: 
  - Returns the FPS speed of the file.

- **`get_line_frequency() -> float`**: 
  - Returns the line frequency in Hz of the file.

- **`get_y_dims() -> int`**: 
  - Returns the Y pixel dimensions of the file.

- **`get_x_dims() -> int`**: 
  - Returns the X pixel dimensions of the file.

- **`get_initial_pix_nm_scaling() -> float`**: 
  - Returns the initial pixel-to-nanometre scaling factor of the first frame.

- **`get_cw_channel() -> str`**: 
  - Returns the current channel.

- **`get_channels_list() -> list`**: 
  - Returns the list of available channels.

- **`get_file_metadata() -> dict`**: 
  - Returns the file metadata as a dictionary.

- **`get_frames_metadata_per_frame(frame_no: int) -> dict`**: 
  - Returns the metadata for a specific frame.

- **`get_frames_metadata() -> dict`**: 
  - Returns the metadata for all frames.

- **`get_frames() -> np.ndarray`**: 
  - Returns the image data.

### Output

- **`output_file_data(show_image_data: bool = False)`**: 
  - Prints out the file path, file extension, file metadata, and optionally the image data for debugging purposes.

### Utility

- **`__eq__(self, other) -> bool`**: 
  - Compares two `MediaStorage` instances for equality by comparing their attributes.

- **`copy() -> MediaStorage`**: 
  - Creates a deep copy of the `MediaStorage` instance.

- **`__repr__()`**: 
  - Returns a string representation of the `MediaStorage` instance.

- **`reset()`**: 
  - Resets all stored data to `None`.