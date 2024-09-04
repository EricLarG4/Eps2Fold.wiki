# Use of the app

There are three main tabs that can be accessed from the left sidebar: File input, Data plots, and PCA.

All sidebars (hamburger or cogs icon) and sidebar and box contents (arrow heads or minus signs) are collapsible.

## 1. File input

This is where the reference and user files can be loaded, at the top of the sidebar. A reference file is supplied: `data/Reference data.xlsx`, but can be modified or entirely replaced with a custom file provided the table format is preserved.

An example of user file is also available: `data/User data.xlsx`.

![File upload in the sidebar.](README_insertimage_1.png)

The information and data are displayed in the main window, through a series of tabs. All tables allow filtering, sorting and exporting (copy, .csv, .xlsx).

## 2. Data plot

Clicking on view plots changes the main window content to the UV-vis, IDS, and CD plots (in individual tabs). The left panel shows the reference data, and the right panel the user one. 

Data **shown on the figures** can be filtered using the corresponding right-sidebars. These filters do not filter-out source data, which will remain included in the PCA analysis. 

CD and IDS plots can be colored by a number of different parameters, and be shown as individual panels (by oligonucleotide), superimposed spectra, or mean spectra (grouped by the coloring variable). 

The sidebar contains a number of filters that are applied on the **source** data. Filtered-out data will not be visible in the tables and plots and will be excluded from the PCA analysis.

The choice of IDS normalisation and choice of wavelength range is also performed in this section of the sidebar.

## 3. PCA

Clicking on view PCA displays the results of the PCA analysis for CD alone, IDS alone, or CD+IDS data (in individual tabs). At the bottom of the window, a number of PCA analytics are shown.

For both the results and the analytics, there are two panels (left and right) that contain the same information, for comparison purposes. 

### 3.1. Results

Individual coordinates tabs show the results for the reference set alone, and the predictions tabs include the user data. 

Colors and shapes of data points can be customized. Whenever identical, polygons will be drawn to define areas in which oligonucleotides share similar spectral properties. Choices include numerous structural properties as well as the result of k-means clustering. The number of k-means center and the algorithm can be changed in the left sidebar.

The dimensions to display can be selected in the right sidebar. 3D plots require three dimensions, obviously. 2D plots will only consider the first two dimensions in the list, if more than two have been selected. The total number of retained dimensions can be changed in the left sidebar.

In the case of CD+IDS data, it is strongly recommended to scale data to variance (left sidebar).

### 3.2. Analytics

The scree plots shows the contribution of each dimension to the total variance. 
The factor map highlights the wavelengths at which each dimension contributes relative to others. 
The correlation circle is an indicator of the capability of the selected dimensions to properly account for the variables (the closer to 1, i.e. the edge of the circle, the better).
The fourth tab show the variable contributions in the selected dimensions.
The total within sum of square and gap statistic are two ways to assess the optimal number of clusters.
