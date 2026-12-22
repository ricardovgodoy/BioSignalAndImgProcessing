# Biosignal and Image Processing

Python notebooks from the course *Processing of Medical Signals and Images*, an 80-hour course that I taught in 2025 for the BSc in Biomedical Engineering at Hospital Israelita Albert Einstein, São Paulo, Brazil. The first half covers biosignals (ECG, EMG, PCG and speech) and the second half covers medical images.

The course was taught in Portuguese. All the notebooks are available in both languages:

- [`assignments/en`](assignments/en): English
- [`assignments/pt`](assignments/pt): Portuguese

Each notebook has a button that opens it in Google Colab, and nothing needs to be installed there.

## Biosignals

| Notebook | Content |
|---|---|
| [Lesson 3](assignments/en/lesson_03_sampling_and_aliasing.ipynb) | Discrete signals, sampling and aliasing. Effect of a low sampling rate on ECG peak detection |
| [Lessons 5 and 6](assignments/en/lesson_05_06_dft_and_fft.ipynb) | DFT written by hand and compared with the FFT, circular convolution |
| [Lesson 7](assignments/en/lesson_07_time_domain_filters.ipynb) | Derivative, moving average and synchronised averaging filters applied to ECG |
| [Lesson 8](assignments/en/lesson_08_frequency_domain_filters.ipynb) | Butterworth and notch filters, removal of 60 Hz interference from ECG |
| [Lesson 10](assignments/en/lesson_10_emg_analysis.ipynb) | EMG envelope, RMS, zero crossings and turns count, compared with respiratory airflow |
| [Lessons 12 and 13](assignments/en/lesson_12_13_ar_models.ipynb) | Autoregressive models, choice of the order, effect of baseline wander |
| [EMG demonstration](assignments/en/demo_emg_gestures.ipynb) | Eight-channel EMG of three hand gestures: spectra and time-domain features |
| [Extra](assignments/en/extra_speech_and_pcg.ipynb) | Segmentation of speech into voiced, unvoiced and silence, and exercise with PCG recordings |

## Medical images

The chapters are from *Digital Image Processing*, by Gonzalez and Woods.

| Notebook | Content |
|---|---|
| [Lesson 17](assignments/en/lesson_17_image_fundamentals.ipynb) | Resolution, quantisation, interpolation and histograms (chapter 2) |
| [Lesson 18](assignments/en/lesson_18_spatial_enhancement.ipynb) | Intensity transformations, histogram equalisation, CLAHE and spatial filters (chapter 3) |
| [Lesson 19](assignments/en/lesson_19_frequency_enhancement.ipynb) | 2D DFT, low-pass, high-pass and homomorphic filters (chapter 4) |
| [Lesson 20](assignments/en/lesson_20_enhancement_practice.ipynb) | Practice with the content of lessons 17 to 19 |
| [Lesson 21](assignments/en/lesson_21_restoration.ipynb) | Periodic noise, motion blur, inverse and Wiener filters (chapter 5) |
| [Lesson 22](assignments/en/lesson_22_segmentation.ipynb) | Edge detection, thresholding and region growing (chapter 10) |
| [Lesson 23](assignments/en/lesson_23_wavelets.ipynb) | 1D and 2D wavelet transforms (chapter 7) |
| [Extra](assignments/en/extra_colour_morphology_compression.ipynb) | Colour, morphology and compression (chapters 6, 9 and 8) |

## Assignments and practices

| Notebook | Content |
|---|---|
| [Assignment 1](assignments/en/assignment_1_ecg_filters.ipynb) | Choose and tune filters for three noisy ECG signals |
| [Assignment 2](assignments/en/assignment_2_emg_random_forest.ipynb) | Classify hand gestures from EMG with a random forest, using raw data and then features |
| [Practice 3](assignments/en/practice_3_descriptors_and_classification.ipynb) | Shape and texture descriptors, template matching, naive Bayes and MLP |
| [Final practice](assignments/en/final_practice_blood_cells.ipynb) | Segment, describe and classify blood cells (BloodMNIST) |

The two assignments have blanks for the students to fill in, so they stop with an error until these are completed.

## Running locally

```bash
git clone https://github.com/ricardovgodoy/BioSignalAndImgProcessing.git
cd BioSignalAndImgProcessing
pip install -r requirements.txt
jupyter lab
```

Some notebooks download data the first time they run: a brain MRI from scikit-image, BloodMNIST, and the EMG recordings of the demonstration and of assignment 2.

## Data

The files in [`data`](data) are from the signal files that accompany R. M. Rangayyan's book *Biomedical Signal Analysis* (IEEE Press and Wiley).

| File | Signal | Sampling rate |
|---|---|---|
| `ecg_lfn.dat` | ECG with low-frequency noise | 1000 Hz |
| `ecg_hfn.dat` | ECG with high-frequency noise | 1000 Hz |
| `ecg2x60.dat` | ECG with 60 Hz interference | 200 Hz |
| `emg_dog2.dat` | EMG of the diaphragm of a dog, two respiratory cycles | 10 kHz |
| `emg_dog2_env.dat`, `emg_dog2_flo.dat` | Envelope of the same EMG and airflow | 1000 Hz |
| `pec1.dat`, `pec33.dat`, `pec52.dat` | PCG, ECG and carotid pulse | 1000 Hz |
| `safety.wav` | The word "safety", with background noise | 8 kHz |

## Contact

Ricardo V. Godoy, [ricardovgodoy.com](https://ricardovgodoy.com)
