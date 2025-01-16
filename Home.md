# Finding Your Processed Images

After processing your panoramic images with Facebook Pano Prepper, you'll find your output files organized in timestamped batch folders. Here's how to locate and use your processed images.

## Standard Processing Mode

When processing images with default settings (Multi-Resolution Support disabled):

1. Navigate to your output folder (configurable in Settings)
2. Open the most recent timestamped folder (format: `YYYY-MM-DD_HH-mm-ss`)
3. You'll find:
   - Your processed images with "360_" prefix
   - A processing report (`processing_report.txt`)
   - An HTML viewer file (`viewer.html`)

**For Facebook Upload**: Use the files with the "360_" prefix directly. These are your processed panoramic images ready for Facebook.

## Multi-Resolution Mode

When processing with Multi-Resolution Support enabled:

### Local Web Server Disabled
1. Navigate to your output folder
2. Open the most recent timestamped folder
3. You'll find:
   - Your processed images with "360_" prefix
   - A `resolutions` subfolder containing different resolution versions
   - A processing report (`processing_report.txt`)
   - An HTML viewer file (`viewer.html`)

**For Facebook Upload**: Use the files with the "360_" prefix from the main folder. The additional resolutions in the `resolutions` folder are only for the local viewer.

### Local Web Server Enabled
1. Navigate to your output folder
2. Open the most recent timestamped folder
3. You'll find:
   - Your processed images with "360_" prefix
   - A `tiles` subfolder containing multi-resolution tiles
   - A processing report (`processing_report.txt`)
   - An HTML viewer file (`viewer.html`)

**For Facebook Upload**: Use the files with the "360_" prefix from the main folder. The tiles in the `tiles` folder are only for the local viewer.

## Testing Your Images

Before uploading to Facebook, you can:
1. Open the `viewer.html` file in your web browser
2. Test the 360° functionality
3. Check the processing report for any warnings or issues

> **Note**: The HTML viewer requires an internet connection to load the panorama viewer library.
> If using the Local Web Server option, the viewer will only work while Facebook Pano Prepper is running.

## File Structure Example
```
Output Folder/
└── 2024-01-20_14-30-45/
├── 360_MyPanorama.jpg # Upload this to Facebook
├── processing_report.txt
├── viewer.html
└── resolutions/ # Only present with Multi-Resolution enabled
├── MyPanorama_low.jpg
├── MyPanorama_medium.jpg
└── tiles/ # Only present with Web Server enabled
└── [tile files]
```

## Need Help?

If you're having trouble locating your files or have questions about which file to use, please:
1. Check the processing report for any error messages
2. Open an issue on our GitHub page
3. Include details about your processing settings and any error messages