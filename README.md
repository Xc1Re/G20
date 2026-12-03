# G20 — Heart Rate Estimation

MPHY0058 group coursework: heart-rate estimation from an optical sensor recording and a fingertip video.

Before following these steps, create the course Conda environment using the setup instructions provided for MPHY0058.

## Environment

Use the course Conda environment, `MPHY0058_environment`, with NumPy, SciPy and Matplotlib installed. Part B also requires **OpenCV**. Its Python import name is **`cv2`**.

OpenCV 4.13.0 was used during development.

## Install OpenCV

Run these commands in **Miniforge Prompt**, or a terminal with Conda available:

```bash
conda activate MPHY0058_environment
conda install -c conda-forge "opencv=4.*"
```

If Conda asks `Proceed ([y]/n)?`, enter `y` and wait for installation to finish.

Check the installation in the same environment:

```bash
python -c "import cv2; print(cv2.__version__)"
```

A version number confirms that OpenCV can be imported.

## Run the notebook

1. Open the project folder in VS Code.
2. Open `G20 course work-1.ipynb`.
3. Select the `MPHY0058_environment` notebook kernel. Restart the kernel if OpenCV was just installed.
4. Run all cells from the top of the notebook.

Keep both input files in the project’s `data` folder:

- `data/heart_beat_signal.csv`
- `data/video_of_finger.MOV`

The video is stored using Git LFS. If cloning the repository, install Git LFS and run `git lfs pull` from the project folder to obtain the full video.

Package reference: [OpenCV on conda-forge](https://anaconda.org/conda-forge/opencv).
