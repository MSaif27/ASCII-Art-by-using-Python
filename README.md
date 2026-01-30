# ASCII Art Generator

A Python project that converts images into ASCII art representations.

## Description

This project takes an image file as input and converts it into ASCII art by mapping pixel brightness values to ASCII characters. It's particularly useful for creating text-based versions of portraits or other images.

## Features

- Converts images to grayscale
- Handles images with alpha channels (transparency)
- Adjusts aspect ratio for proper ASCII representation
- Customizable width parameter for output resolution
- Saves ASCII art to a text file

## Requirements

- Python 3.x
- OpenCV (`cv2`)

## Installation

Install the required dependency:

```bash
pip install opencv-python
```

## Usage

Run the script:

```bash
python ascii.py
```

The script converts the specified image and outputs the ASCII art to both the console and a text file.

## Configuration

You can modify the following parameters in `ascii.py`:

- **Image path**: Update the path in the `image_to_ascii()` call to point to your image
- **Width**: Adjust the `width` parameter (default: 80) to control the output resolution

## ASCII Characters

The project uses the following ASCII characters for mapping brightness levels:
```
@%#*+=-:. 
```

Characters toward the beginning represent darker pixels, while spaces represent lighter pixels.

## Example Output

The `virat_portrait_ascii.txt` file contains an example ASCII art output of a portrait.

## Notes

- The aspect ratio is maintained automatically
- Images with transparency are converted to RGB on a white background
- Higher width values produce more detailed ASCII art but wider output
# ASCII-Art-by-using-Python
