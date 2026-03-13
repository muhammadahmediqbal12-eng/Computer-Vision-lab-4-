# Computer-Vision-lab-4-
Image Enhancement Techniques
This notebook demonstrates various image enhancement techniques using OpenCV and Matplotlib.

1. Negative Transformation
This technique inverts the pixel intensities of a grayscale image. It is particularly useful for enhancing white or gray detail embedded in dark regions of an image, such as in medical imaging (e.g., X-rays).

2. Log Transformation
Log transformation is used to map a narrow range of dark input values into a wider range of output values, and a wider range of bright input values into a narrower range of output values. It's effective for brightening dark areas of an image, like astronomical images.

3. Gamma Correction
Gamma correction (or power-law transformation) is used to control the overall brightness of an image. A gamma value less than 1 (e.g., 0.4) will brighten the image, while a gamma value greater than 1 will darken it. It's often used to adjust images captured under non-ideal lighting conditions.

4. Contrast Stretching
Contrast stretching (also called normalization) expands the range of pixel intensity values. It linearly scales the pixel values to the full range of 0-255, enhancing the contrast of images that are either too dark or too bright, such as low-light surveillance footage.

5. CLAHE (Contrast Limited Adaptive Histogram Equalization)
CLAHE is an advanced form of histogram equalization that operates on small regions of the image, called 'tiles', rather than the entire image. Each tile's histogram is equalized, and to avoid over-amplification of noise, contrast limiting is applied. This method is effective for enhancing local contrast and bringing out details in images, especially in scanned documents or medical images, where global histogram equalization might over-enhance noise in uniform areas.
