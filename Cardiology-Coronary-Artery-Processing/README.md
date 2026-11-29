# Cardiology Coronary Artery Image Processing

## Project Overview
This project explores image-processing techniques to enhance the visibility of coronary artery structures in angiographic images. It uses OpenCV-based methods to improve vessel visibility and suppress unwanted image details.

## Objectives
- Enhance coronary artery visibility.
- Reduce noise and unwanted background details.
- Preserve important vessel structures.
- Support 16-bit grayscale input.
- Evaluate processing quality and execution time.

## Dataset
The project uses the **ARCADE (Automatic Region-based Coronary Artery Disease diagnostics)** dataset.

- Dataset images used for quality evaluation: 20 validation images.
- Original ARCADE images used for evaluation are 8-bit grayscale images.
- A separate synthetic 16-bit image was used to test 16-bit input compatibility and benchmark execution time.

## Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib
- Google Colab

## Image Processing Pipeline
The pipeline includes:
1. Contrast enhancement using CLAHE.
2. Noise reduction using median filtering.
3. Multi-scale morphological black-hat filtering.
4. Response normalization and thresholding.
5. Morphological opening to remove small unwanted regions.

## Evaluation Results

| Version | Precision | Recall | Dice Score |
|---|---:|---:|---:|
| V1 | 0.4713 | 0.8146 | 0.5811 |
| V2 | 0.4357 | 0.7822 | 0.5477 |

V1 achieved better results across all three reported metrics on the evaluated validation images.

## Performance Benchmark

The V2 pipeline was benchmarked using a synthetic 512 × 512 uint16 image over 100 iterations.

- Average latency: 16.802 ms
- Minimum latency: 14.009 ms
- Maximum latency: 32.671 ms
- 95th percentile latency: 25.566 ms
- Average throughput: 59.52 FPS

**Note:** These latency measurements were obtained using synthetic input, not actual 16-bit angiography images. Performance may vary depending on hardware and image characteristics.

## Limitations
- ARCADE images used for quality evaluation are 8-bit, not native 16-bit images.
- Synthetic 16-bit input was used to test datatype compatibility.
- Rib, spine, and lung suppression have not been independently validated.
- The pipeline can produce false-positive vessel responses.
- Evaluation was performed on a limited set of 20 validation images.
- This is an experimental image-processing prototype and is not intended for clinical diagnosis.

## Future Improvements
- Evaluate on genuine 16-bit coronary angiography images.
- Improve false-positive suppression.
- Develop dedicated anatomical structure suppression.
- Expand testing across larger datasets and different hardware.

## Disclaimer
This project is developed for educational and research purposes only. It is not a clinically validated medical diagnostic system.
