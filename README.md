# Mineralisation_potential_Limerick_Basin
Mineralisation potential modelling of the Limerick Igneous Suite (SW Ireland) using integrated aero-magnetic and aero-radiometric data. Computes magnetic derivatives, K/eTh alteration ratio, and lineament density, integrated via weighted overlay to produce classified prospectivity maps for mineral exploration targeting.


Mineralisation Potential Modelling – Limerick Igneous Suite (SW Ireland)

This repository presents an integrated geophysical workflow for modelling mineralisation potential in the Limerick Igneous Suite, SW Ireland, using aero-magnetic and aero-radiometric datasets. The objective is to transform processed survey data into geologically meaningful layers and generate a Mineralisation Potential Index (MPI) for exploration targeting.

The magnetic workflow includes regional trend removal to obtain magnetic anomaly, computation of First Vertical Derivative (FVD) using FFT, and calculation of the full 3D Analytic Signal (AS). The Analytic Signal enhances structural boundaries, lithological contacts, and intrusive features that may control mineralisation.

Radiometric modelling involves gridding Potassium (K), Thorium (eTh), and Uranium (eU) data, followed by computation of the K/eTh ratio to highlight potassic hydrothermal alteration zones. These layers are reclassified into High, Medium, and Low favourability classes.

Structural analysis is performed using edge enhancement (Sobel filtering), Canny edge detection, and Probabilistic Hough Transform to extract lineaments. True lineament density (m/m²) is calculated to quantify structural intensity and identify fracture corridors.

Three key exploration indicators are integrated using a weighted overlay approach:

Analytic Signal (41.1%) – magnetic contrasts

K/eTh Ratio (32.6%) – alteration intensity

Lineament Density (26.3%) – structural control

The final Mineralisation Potential Index (MPI) map is classified into High, Medium, and Low prospectivity zones, highlighting areas where structural, magnetic, and alteration responses overlap.

The workflow is fully implemented in Python using NumPy, Pandas, SciPy, and Matplotlib, with outputs exported as gridded CSV files and high-resolution maps.

This project demonstrates a reproducible, multi-parameter geophysical approach for preliminary mineral exploration targeting.
