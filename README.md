# G20 — Heart Rate Estimation from an Optical Sensor and a Fingertip Video

MPHY0058 Introduction to Programming in Biomedical Engineering — Group Coursework (Group 20).

| Name | GitHub username |
|---|---|
| Minnan Tan | Tmn1204 |
| Eric Xia | Xc1Re |
| Simon Sun | samaritan512 |
| Ruihan Liu | HannahLiu528 |
| Gongchen Sun | Jofhaif |

## Project structure

| Item | Contents |
|---|---|
| `G20 course work-1.ipynb` | Jupyter notebook containing all code for Part A (optical sensor) and Part B (fingertip video) |
| `G20 Report.docx` | Report explaining the methods, results and limitations |
| `data/` | Input files: `heart_beat_signal.csv` and `video_of_finger.MOV` |
| `figures/` | PNG figures saved by the notebook for both parts of the analysis |
| `results/` | CSV files containing signals, pulse intervals, window-optimisation results and heart rate estimates |

## Requirements

Use the course Conda environment, `MPHY0058_environment`, with NumPy, SciPy and Matplotlib installed. If this environment is not installed, create it using the module's setup instructions first. Part B also requires **OpenCV**, imported in Python as **`cv2`**.

Group members use OpenCV **4.13.0** and **5.1.0** in their environments. The installation instructions below show how to install either version. The notebook prints the installed version in Section 2.1.2.

## Install OpenCV

Open **Anaconda Prompt** or **Miniforge Prompt**, depending on your Conda installation, and run:

```bat
conda activate MPHY0058_environment
conda install -c conda-forge "opencv=4.13.0"
```
Alternatively, you can install OpenCV 5.1.0:

```bat
conda install -c conda-forge "opencv=5.1.0"
```

Choose either version; only one needs to be installed. If you already have OpenCV 5.1.0 installed, you can continue using it.

Enter `y` if asked `Proceed ([y]/n)?`. Check the installation in the same environment:

```bat
python -c "import cv2; print(cv2.__version__)"
```

A printed version number confirms that OpenCV can be imported.

## Run the notebook

1. In the same activated prompt, go to the project folder and open it in VS Code. On Windows, replace the example path below with your actual project path:

   ```bat
   cd /d "C:\path\to\G20"
   code .
   ```

   Starting VS Code from the activated environment helps it find the required runtime libraries on Windows.

2. Open `G20 course work-1.ipynb` and select the `MPHY0058_environment` kernel.
3. Click **Restart**, then **Run All**. Allow the video-processing cells to finish; execution time depends on the computer.
4. Save the notebook after execution to retain the outputs.

Run the notebook with the project root as the working directory so that its relative paths find `data/` and save outputs in the correct folders.

## Generated figures and CSV files

The notebook automatically creates the output folders if they do not already exist:

- **`figures/`** contains the saved PNG plots, including the optical-sensor signals, grayscale video frame, mean grayscale signal, FFT spectra and peak-detection results. Use the saved images from this folder when adding figures to the report.
- **`results/`** contains CSV exports produced by the final notebook cell. These include the optical and video signals, pulse intervals, moving-average window comparison and heart rate summary.

The heart rate estimates are summarised in `results/heart_rate_summary.csv`.

## Results

| Recording | FFT (BPM) | Peak detection (BPM) |
|---|---|---|
| Optical sensor (approximately 30.4 s) | 55.15 | 55.53 |
| Fingertip video (approximately 61.8 s) | 71.87 | 71.95 |

The two recordings are separate measurements. Agreement between FFT and peak detection indicates consistency within each recording; it does not establish accuracy against an independent reference.

## Note on the video file

The video is stored using **Git LFS**. After cloning, make sure Git LFS is installed, then run the following commands from the project folder to download the full video:

```bat
git lfs install
git lfs pull
```

Package reference: [OpenCV on conda-forge](https://anaconda.org/conda-forge/opencv).