# Computer Vision Projects (CS-342)

Four classical computer-vision projects written for the **Computer Vision (CS-342)** course at the Ramakrishna Mission Vivekananda Educational and Research Institute (RKMVERI), Belur. Instructor: Br. Tamal Mj. Each project is a small implementation from first principles (filtering, Hough transform, Harris corners, camera geometry), run on a set of images and kept together with its result images.

| # | Project | Core idea |
|---|---------|-----------|
| 1 | [Hybrid images](#1-hybrid-images) | Low-pass one image, high-pass another, add them |
| 2 | [Line and circle detector](#2-line-and-circle-detector-hough-transform) | Hough voting on an edge map |
| 3 | [Harris corners + SIFT matching](#3-harris-corners-and-sift-matching) | Own Harris detector, SIFT descriptors, match two views |
| 4 | [Camera calibration and fundamental matrix](#4-camera-calibration-and-fundamental-matrix-with-ransac) | DLT projection matrix, 8-point algorithm, RANSAC |

The code is Python (NumPy, OpenCV, Matplotlib) in Jupyter notebooks plus a `student_code.py` per project holding the functions that were implemented.

---

## 1. Hybrid images

![Hybrid images: low-frequency image, high-frequency image and the resulting hybrid](docs/p1_hybrid_images.jpg)

*Each row: low-pass-filtered image, high-pass-filtered image, and their weighted sum (the hybrid). Rows: dog + cat, bird + plane, fish + submarine.*

**Task.** Build a hybrid image: the coarse structure of one picture blended with the fine detail of another, so that the image changes with viewing distance.

**Method.** `my_imfilter` is a hand-written 2-D filtering routine (zero padding, direct loops, works for any channel count and non-square odd kernels; OpenCV filtering is not used). `create_hybrid_image` low-passes image 1 with a Gaussian kernel, builds the high-pass of image 2 as the image minus its Gaussian-blurred version, and adds the two with a weight (`first_weight`). Results are clipped to the valid range. `results/given` holds the supplied image pairs, `results/mine` holds pairs chosen by the author; folder names such as `narutosasuke_cutoff7_0.5` record the Gaussian cut-off and the blending weight used. Each result folder also contains the multi-scale view (`hybrid_image_scales_*.jpg`).

Folder: [`Project_1_A_Deeper_Look_into_Hybrid_Images`](Project_1_A_Deeper_Look_into_Hybrid_Images) (code in `code/`, outputs in `results/`). A written report for this project is not in the repository.

## 2. Line and circle detector (Hough transform)

![Hough line and circle detection on coins, road signs and a Sudoku grid](docs/p2_lines_circles.jpg)

*Top: input, detected line, detected circles (coins). Bottom: detections on road signs and a Sudoku grid. Red = lines, green = circles.*

**Task.** Detect straight lines and circles in an image without using any library Hough function.

**Method.** `student_code.py` implements `hough_lines_vote_acc` (a (rho, theta) vote accumulator over the edge pixels), `hough_circles_vote_acc` (a centre accumulator for a given radius) and `find_circles` (searches a radius range, picks accumulator peaks above a threshold with a neighbourhood suppression). Edge maps come from a preprocessing step in `utils.py` (grey, erode, blur, then Canny); peaks are picked with `hough_peaks`. The notebooks `proj2.ipynb` and `mine_imple.ipynb` run the detectors on the provided inputs (`data/`) and on extra images (`data/extra/`: road signs, Sudoku, a group illustration).

**Results.** Qualitative only; no accuracy numbers were recorded. On the coin photo the circle detector finds the coins; the line detector returns one strong line (the pen). Intermediate accumulators and edge maps are in `results/image_bckup/`.

Folder: [`Project_2_Traditional_Lines_and_Circle_Detector`](Project_2_Traditional_Lines_and_Circle_Detector). No report is in the repository.

## 3. Harris corners and SIFT matching

![Harris pipeline on Notre Dame and SIFT matches on three image pairs](docs/p3_harris_sift.jpg)

*Top: Notre Dame, image gradients Ix, Iy and Ixy, thresholded Harris response, after non-maximum suppression, and the final corners. Bottom: matches between two views of Notre Dame, the Pantheon and a dormitory building.*

**Task.** Detect interest points with a Harris detector written by hand (`cv2.cornerHarris` is not allowed), describe them with SIFT and match them across two views of the same scene.

**Method.** `harris_corners` in `student_code.py` blurs the grey image, computes Sobel derivatives, smooths Ix, Iy and the product Ixy with a Gaussian, evaluates the Harris response `det(M) - alpha * trace(M)^2` (alpha = 0.04, window 5) and keeps points above a threshold after non-maximum suppression (`nms_size = 10`). `get_keypoints` converts the surviving corners into OpenCV keypoints whose size and orientation come from the local gradient, dropping those with a small gradient magnitude. SIFT descriptors are then computed at those keypoints (`cv2.xfeatures2d.SIFT_create`, which needs `opencv-contrib`) and matched with a brute-force L2 matcher with cross-check; the ten best matches are drawn. Image pairs are in `data/` (Notre Dame, Pantheon, Statue of Liberty, Gaudi's Episcopal Palace, a dormitory and a Paris sleeping-beauty pair).

**Results.** Qualitative match visualisations in `results/results/`; no matching-accuracy figures are recorded. `Other detectors.ipynb` additionally tries other OpenCV detectors for comparison.

Folder: [`Project_3_Detecting_Features_via_Modified_Harris_Corners_and_Matching_them_using_SIFT`](Project_3_Detecting_Features_via_Modified_Harris_Corners_and_Matching_them_using_SIFT). No report is in the repository.

## 4. Camera calibration and fundamental matrix with RANSAC

![Projected vs actual points, estimated camera position, and epipolar lines](docs/p4_calibration.jpg)

*Left: actual and projected 2-D points. Middle: 3-D points and the estimated camera centre (red cross). Right: epipolar lines on the image from the 8-point fundamental matrix.*

![ORB matches, RANSAC inliers and epipolar lines for Mount Rushmore](docs/p4_ransac.jpg)

*Mount Rushmore pair. Top left: all ORB matches. Bottom left: matches kept by RANSAC. Right: epipolar lines from the RANSAC fundamental matrix.*

**Task.** Study camera and scene geometry: estimate a camera projection matrix from known 3-D/2-D correspondences, estimate the fundamental matrix between two views, and make it robust to wrong matches.

**Method** (as described in the report):
- Projection matrix: homogeneous linear system from the 3-D/2-D point pairs, solved by least squares with `m34 = 1`; the camera centre follows as `C = -Q^-1 m4`.
- Fundamental matrix: 8-point algorithm, solved with SVD.
- Real image pairs (Mount Rushmore, Notre Dame, Gaudi's Episcopal Palace, Woodruff Dorm): ORB features instead of SIFT, then RANSAC around the 8-point estimator to keep the matches that agree with one fundamental matrix; coordinates are normalised, which helped the Gaudi pair.

**Results** (from the report): on the calibration scene the projection matrix has a total residual of 0.044535 and the camera centre is estimated at (-1.5126, -2.3517, 0.2827). ORB found 1214 (Mount Rushmore), 1259 (Notre Dame), 1031 (Gaudi) and 1160 (Woodruff) features; RANSAC reduces these to a clean subset of matches, and the Rushmore pair is described as the easiest while Notre Dame and Gaudi are harder. All result images are in `results/`.

Folder: [`Project_4_Camera_Calibration_and_Fundamental_Matrix_Estimation_with_RANSAC`](Project_4_Camera_Calibration_and_Fundamental_Matrix_Estimation_with_RANSAC)

**Report:** [Camera Calibration and Fundamental Matrix Estimation with RANSAC (PDF, 10 pages)](https://github.com/seshadri-c/Computer-Vision-Projects-CS-342/blob/master/Project_4_Camera_Calibration_and_Fundamental_Matrix_Estimation_with_RANSAC/results/JIMUT_REPORT.pdf). The write-up credits Jimut Bahan Pal (RKMVERI) as its author, with Br. Tamal Mj as supervisor; it is included here as the report for this project.

---

## Repository structure

```
Project_1_A_Deeper_Look_into_Hybrid_Images/
    code/        student_code.py, utils.py, notebooks (proj1.ipynb)
    results/     given/, mine/, extra_files/
Project_2_Traditional_Lines_and_Circle_Detector/
    code/        student_code.py, utils.py, proj2.ipynb, mine_imple.ipynb
    data/        input images (+ extra/)
    results/     image_bckup/
Project_3_Detecting_Features_via_Modified_Harris_Corners_and_Matching_them_using_SIFT/
    code/        student_code.py, utils.py, proj3.ipynb
    data/        image pairs
    results/     results/
Project_4_Camera_Calibration_and_Fundamental_Matrix_Estimation_with_RANSAC/
    code/        student_code.py, utils.py, proj4.ipynb
    data/        point files and image pairs
    results/     result images + report PDF
docs/            figures used in this README
```

## How to run

Inferred from the notebooks (no requirements file is provided). You need Python 3 with `numpy`, `matplotlib`, `jupyter`, `opencv-python` and, for Project 3, `opencv-contrib-python` (SIFT; older OpenCV 3/4.x builds expose it as `cv2.xfeatures2d`). Project 4 also uses `plotly` for the 3-D view in some cells.

```bash
git clone https://github.com/seshadri-c/Computer-Vision-Projects-CS-342.git
cd Computer-Vision-Projects-CS-342/Project_4_Camera_Calibration_and_Fundamental_Matrix_Estimation_with_RANSAC/code
jupyter notebook proj4.ipynb      # likewise proj1.ipynb / proj2.ipynb / proj3.ipynb in the other projects
```

Notebooks read images with relative paths (`../data/...`) and write to `../results/`, so launch them from the project's `code/` folder.

## Author

Seshadri Mazumder, RKMVERI (M.Sc. coursework). More at [seshadri-c.github.io](https://seshadri-c.github.io).
