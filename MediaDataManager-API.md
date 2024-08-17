# MediaDataManager API Documentation

This API documentation outlines the functionality of the `MediaDataManager` class, a singleton class that manages media data across different view modes, handling both file and folder-based media inputs. The class provides an interface for manipulating and retrieving media data through various operations such as setting modes, loading data, copying storage, and more.

## Overview

The `MediaDataManager` class is a singleton, meaning only one instance of this class exists throughout the application. It manages media data storage for different modes (`Target` and `Preview` by default) and allows operations such as loading new media files or folders, switching between modes, and comparing or copying storage data across modes.

## Initialization

The `MediaDataManager` class is initialized as a singleton, so direct instantiation should be avoided. Instead, the class automatically manages its instance creation internally.

## Constants

- **`DEFAULT_VIEW_MODES`**: List of default view modes (`['Target', 'Preview']`).

## Signals

- **`new_file_loaded`**: Emitted when a new file or folder is successfully loaded.
- **`current_mode_changed(str)`**: Emitted when the current view mode is changed.

## Methods

### Constructor & Initialization

- **`__new__(cls)`**: Singleton pattern to ensure only one instance of `MediaDataManager` exists.
- **`__init__()`**: Empty initializer; all initializations are handled in `_initialize`.

### Mode Management

- **`set_mode(mode: str)`**: Sets the current view mode. Raises `ValueError` if the mode is invalid.
- **`get_mode() -> str`**: Returns the current view mode.
- **`get_mode_list() -> list`**: Returns a list of all available storage modes.

### Data Loading

- **`load_new_file_data(file_path: str, file_ext: str, frames: np.ndarray | list | tuple, file_metadata: list, channels: list)`**: Loads data for a new file, propagates storage across modes, and switches to the `Target` mode.
- **`load_new_folder_data(folder_path: str, dominant_file_ext: str, frames: np.ndarray | list | tuple, folder_metadata: list, channels: list)`**: Loads data for a new folder, propagates storage across modes, and switches to the `Target` mode.

### Storage Management

- **`compare_storages(storage_type1: str, storage_type2: str) -> bool`**: Compares two storage instances and returns `True` if they are equal, `False` otherwise.
- **`copy_storage(from_type: str, to_type: str)`**: Copies one storage instance to another. Raises `ValueError` if the source type is invalid.
- **`copy_storage_across_dict(from_type)`**: Copies the storage from the specified mode across all other modes.
- **`switch_to_preview()`**: Switches to the `Preview` mode, copying the current mode's storage to the `Preview` storage.
- **`accept_changes()`**: Copies the `Preview` storage data to the `Target` mode and sets the mode to `Target`.

### Media Data Management

- **`set_media_data(media: np.ndarray)`**: Sets media data in the current mode. Raises `ValueError` if the provided array does not have 3 dimensions.
  
### Getter Functions

- **`get_file_path() -> str`**: Returns the file path of the current mode.
- **`get_frames_amount() -> int`**: Returns the number of frames in the current mode.
- **`get_initial_x_range() -> float`**: Returns the initial X range (in nm) of the first frame in the current mode.
- **`get_fps_speed() -> float`**: Returns the FPS speed of the file in the current mode.
- **`get_line_frequency() -> float`**: Returns the line frequency (in Hz) of the file in the current mode.
- **`get_y_dims() -> int`**: Returns the Y pixel dimensions of the file in the current mode.
- **`get_x_dims() -> int`**: Returns the X pixel dimensions of the file in the current mode.
- **`get_initial_pix_nm_scaling() -> float`**: Returns the initial pixel/nm scaling factor of the first frame in the current mode.
- **`get_cw_channel() -> str`**: Returns the current channel in the current mode.
- **`get_channels_list() -> list`**: Returns the list of available channels in the current mode.
- **`get_file_metadata() -> dict`**: Returns the file metadata of the current mode.
- **`get_frames_metadata_per_frame(frame_no: int) -> dict`**: Returns the metadata for a specific frame in the current mode.
- **`get_frames_metadata() -> dict`**: Returns the metadata for all frames in the current mode.
- **`get_frames() -> np.ndarray`**: Returns the frames (image data) of the current mode.

### Output Functions

- **`output_file_data(show_image_data: bool = False)`**: Outputs the file data for all modes. If `show_image_data` is `True`, also outputs the image data.
- **`_output_storage_data(storage: MediaStorage, show_image_data: bool)`**: Helper function to print storage data.

### Storage Type Management

- **`add_storage_type(storage_type: str)`**: Adds a new storage type. Does nothing if the storage type already exists.
- **`remove_storage_type(storage_type: str)`**: Removes a storage type if it exists and is not one of the default view modes.

### Reset

- **`reset()`**: Resets all stored data to `None`.