# MPHY0058 Group Coursework (Group 12)

Heart rate estimation from an optical sensor signal (Problem 1) and from a video of a finger on a phone camera (Problem 2).

## Contents

- `heart_rate_analysis.ipynb`: Jupyter notebook with the code for both problems
- `Group12_report.docx` and `Group12_report.pdf`: the report (Word and PDF)
- `data/heart_beat_signal.csv`: optical sensor data for Problem 1
- `figures/`: figures saved by the notebook
- `outputs/`: CSV files saved by the notebook

## Video file

`video_of_finger.MOV` (Problem 2) is 112 MB, which is above GitHub's 100 MB limit for a single file, so it is not in this repository. Download it from the module Moodle page and put it in `data/` before running Problem 2.

## Running the notebook

Problem 2 reads the video with OpenCV, which is not included in the course environment (`MPHY0058_environment.yml`). Install it once inside the course environment:

```
conda activate MPHY0058_environment
pip install opencv-python
```

Then open this folder in VS Code, select the `MPHY0058_environment` kernel and run `heart_rate_analysis.ipynb` from top to bottom.

## Group members and division of work

| Name | GitHub username | Notebook sections | Report sections |
|---|---|---|---|
| Jay Jia | Jayjia111 | 0, 1.1 to 1.3 | 1 Introduction |
| Dayu Zhou | DYAV1 | 1.4 to 1.9 | 2.1, 2.2, 3.1 |
| Yvaine Zhang | YvainZhang713 | 2.1 to 2.4 | 2.3, 3.2 |
| Shiwen Fang | fswuclbme | 2.5 to 2.7, 3 | 4 Discussion, 5 Conclusion |
| Bob Xie | bobxie2006-svg | Code review | Report checking and editing, reference checking |

## Notebook sections

Sections numbered 1.x cover Problem 1, sections numbered 2.x cover Problem 2, and section 3 summarises both.

| Section | Member | What the section does |
|---|---|---|
| 0 | Jay Jia | Imports the libraries, sets the data, figure and output folders, and sets the heart-rate band `F_LOW = 0.7` and `F_HIGH = 4.0` Hz (42 to 240 bpm) |
| 1.1 | Jay Jia | Reads the CSV with `np.genfromtxt` into `time_csv` and `signal_csv` |
| 1.2 | Jay Jia | Plots the sensor signal over time |
| 1.3 | Jay Jia | Calculates the sampling frequency `fs_csv` from the time column, then the Nyquist frequency and the frequency resolution |
| 1.4 | Dayu Zhou | Subtracts the mean from the signal |
| 1.5 | Dayu Zhou | Calculates the spectrum with `np.fft.fft`, the frequency of each value with `np.fft.fftfreq` and the magnitude with `np.abs` |
| 1.6 | Dayu Zhou | Finds the largest spectral peak between 0.7 and 4.0 Hz, multiplies its frequency by 60 to give the heart rate, and plots the spectrum |
| 1.7 | Dayu Zhou | Sets the FFT values outside 0.7 to 4.0 Hz to zero and transforms back to a time signal with `np.fft.ifft` |
| 1.8 | Dayu Zhou | Collects the steps of 1.3 to 1.7 into the function `estimate_heart_rate(time, signal)` |
| 1.9 | Dayu Zhou | Counts beats in the filtered signal with `find_peaks` and converts the mean beat-to-beat interval into a heart rate, as a check on the FFT result |
| 2.1 | Yvaine Zhang | Reads the video frame by frame with OpenCV (`cv2.VideoCapture`), converts each frame to grayscale with `cv2.cvtColor` and takes its mean; also records the frame timestamps and the brightest pixel of each frame |
| 2.2 | Yvaine Zhang | Checks the frame count, frame intervals, sampling frequency, Nyquist frequency, FFT frequency spacing, brightness range and pixel saturation |
| 2.3 | Yvaine Zhang | Plots the mean grayscale brightness over time |
| 2.4 | Yvaine Zhang | Saves the timestamp and mean grayscale brightness series to `outputs/finger_video_brightness.csv` and verifies that it can be reloaded |
| 2.5 | Shiwen Fang | Applies `estimate_heart_rate` to the mean grayscale signal |
| 2.6 | Shiwen Fang | Plots the spectrum, counts beats with `heart_rate_from_peaks` and plots the detected beats |
| 2.7 | Shiwen Fang | Extracts the mean R, G and B values of each frame and calculates the FFT heart rate and relative pulse size for grayscale and each colour channel |
| 3 | Shiwen Fang | Prints a summary table for both problems and saves it to `outputs/heart_rate_results.csv` |

## Workflow

- Everyone commits to `main`.
- Sections are added in the order of the table above (Jay, Dayu, Yvaine, Shiwen), because later sections use variables and functions defined in earlier ones.
- Pull before editing.
- Only one person edits `heart_rate_analysis.ipynb` or `Group12_report.docx` at a time, because these files cannot be merged easily.
- Commit messages say what was added, for example `Add sections 1.4 to 1.6: remove mean, FFT and heart rate from spectral peak`.
