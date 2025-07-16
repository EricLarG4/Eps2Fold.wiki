# Use of the app

The Eps2Fold allows to visualize the raw and processed data of the reference panel, the resulting PCA, and to supply user data for conformation prediction. The basic use of the application requires very few clicks: the reference data is pre-loaded and the resulting PCA plots displayed by default on the main page. When user data is supplied, the plots are automatically updated without any operation necessary from the user.

There are four main tabs that can be accessed from the top navigation bar: [Home](https://github.com/EricLarG4/Eps2Fold/wiki#1-home-tab), [Data](https://github.com/EricLarG4/Eps2Fold/wiki#2-data), [PCA explorer](https://github.com/EricLarG4/Eps2Fold/wiki#3-pca-explorer) and [UV spectrum calculator](https://github.com/EricLarG4/Eps2Fold/wiki#4-uv-spectrum-calculator).

The content of the left sidebar changes as a function of the selected tab and is collapsible.

## 1. Home tab

### 1.1 Main window

The main window is divided into four tabs: Eps2Fold, CD, UV and User data plots, which contain plots. These plots can be easily customized and exported. Full-screen display can be activated by clicking on the *Expand* button at the bottom right of the plot.

<img width="447" height="322" alt="image" src="https://github.com/user-attachments/assets/ea0221c7-0c32-489a-ba62-d91a8f86d3ef" />

#### 1.1.1 PCA and data plots

By default, the main windows displays the PCA and data plots of the Eps2Fold method. The CD counterpart can be visualized by switching to the corresponding tab.

If user data is supplied through the [Data input](https://github.com/EricLarG4/Eps2Fold/wiki#121-data-input) section of the left sidebar, prediction will be carried out automatically.

These plots can be customized through two means:
1. The choice of grouping variable (i.e. the colors applied to data points and spectra), the data normalization and the faceting of data plots, which can be selected in the [Plot options](https://github.com/EricLarG4/Eps2Fold/wiki#122-plot-options) of the left sidebar. These changes apply across PCA and data plots.
2. Cosmetic changes, mostly for export purpose (lines and text size, legend position, etc.), which can be tuned using the options from the right sidebar, collapsed by default. These changes only apply to the figure at hand.

<img width="776" height="316" alt="image" src="https://github.com/user-attachments/assets/5a14a557-5e85-4b26-8306-bd7371026a08" />

*Example of customization of the grouping variable (GBA stacks was selected in the left sidebar) and legend position (now left)*

To export an image, simply right-click on it and save it as a PNG or copy it in the clipboard. Note that, besides the customization options described above, the plots follow dynamically the application theme. If the application follows a dark theme, the plots will have a dark background. To export a white-background plot, simply [switch the application to the light mode](https://github.com/EricLarG4/Eps2Fold/wiki#126-theming).

#### 1.1.2 UV plots

The UV tab display the UV spectra of the reference panel, and of the user, if [user data was supplied](https://github.com/EricLarG4/Eps2Fold/wiki#121-data-input).

<img width="730" height="697" alt="image" src="https://github.com/user-attachments/assets/107b37ab-d70b-4f33-b208-2a86919fad0a" />

#### 1.1.3. User data plots

This tab displays the CD and calculated Eps2Fold from data supplied by the user, if any.

<img width="648" height="568,5" alt="image" src="https://github.com/user-attachments/assets/22eff4fe-4891-460b-8681-6089e30cfd4c" />

### 1.2. Sidebar

#### 1.2.1 Data input

This is where the reference and user files can be loaded. 

The reference file can be downloaded from the sidebar, and modified or entirely replaced with a custom file provided the table format is preserved. By default, the reference panel is already loaded.

An example of user file is also available for download and serve as a template.

To upload a user data file, click on the corresponding browse button, then select your file. After a few seconds, an updated PCA plot should appear.

<img width="232" height="344" alt="image" src="https://github.com/user-attachments/assets/32b09a59-6a90-432b-956f-c2b889ffec40" />

#### 1.2.2. Plot options

This section allows to pick the grouping variable that will be used for PCA and data plots, the data normalization method (no change necessary), and the data plot layout. In particular, one can switch between the panels containing all spectra from a group ("Group panels") or oligonucleotide separately ("Oligo panels").

It is also possible to change the wavelength range of the input data. This is not advised.

#### 1.2.3. Data filters

Here, the data can be filtered by any of the available grouping variables. This is only useful when exploring PCA with new reference data.

#### 1.2.4. User data

User data can also be filtered by Oligonucleotide name. 

The choice of layout of the user data plots (one oligonucleotide per panel, or superimposed) can be selected here.

#### 1.2.5. PCA

The PCA section contains PCA-related settings. 

The *Scale to unit variance* is important as it may provide slightly better results in some cases.

By default, the first two dimensions will be plotted, but the user can explore others with the *Dimensions to plot* selection menu. 
Only 3 dimensions are computed initially; this can be increased with the *PCA dimensions to compute* slider.

#### 1.2.6. Theming

The theming section allows to select the application theme. All themes have a light or dark default, but the user can switch between light and dark modes for any themes by clicking on the 🌞/🌔 toggle on the right hand side of the top navigation bar.

<img width="256" height="67" alt="image" src="https://github.com/user-attachments/assets/cbe64c50-d636-460b-b41a-0e813eda8cc8" />

## 2. Data

The *Data* tab contains all raw and processed data in table format, for both the reference panel and user data, where relevant.
All tables can be filtered, sorted, copied in the clipboard, and exported in csv or Excel file formats.
This is useful for post-processing of the data and figure preparation, outside of the program.

<img width="747" height="450" alt="image" src="https://github.com/user-attachments/assets/e6e3a47d-ab80-4424-8556-01d71c95a49c" />

*Example of the oligonucleotide table from the reference dataset, filtered to only show hybrid topologies, and sorted by increasing number of nucleotides.*

## 3. PCA explorer

The *PCA explorer* tab allows to play with the PCA parameters (see [1.2.5](https://github.com/EricLarG4/Eps2Fold/wiki#125-pca)) and visualize the associated diagnostics.

1. Factor map, showing the contribution of the signal at each wavelength in each of the selected dimensions
2. Correlation circle: Shows the correlation between original variables and principal components and helps interpret the meaning of the components. Vectors represent variables. Their direction and length indicate how well they are represented. Arrows close to the circle’s edge are well represented by the components.
3. Variable contributions: vectors in the Cartesian coordinates onto which the data was projected. Shows which wavelength contributes in which region of the PCA plot. This is useful to understand why a given spectral signature results in a data point with specific coordinates in the PCA plot.
4. Total sum within squares and gap statistics are used to determine the optimal number of clusters.

Data tables are also displayed for information and export.

### 4. UV spectrum calculator

This offers a standalone application to generate theoretical absorbance spectra of oligonucleotides, and provides extinction coefficients at the desired wavelength (defaults at 260 nm).

To use, simply change the sequence in the table: double-click on it and type or paste your sequence.

To get results for several oligonucleotides at once, click on the add oligonucleotide button in the sidebar as many times as necessary and modify the sequences. 

To change the wavelength at which the extinction coefficient are given in the table and the plot, use the slider in the sidebar.

<img width="1015" height="1196" alt="image" src="https://github.com/user-attachments/assets/5fb1ebb2-7679-45d0-96f6-719d7ec43f9c" />

*Example of calculation for four oligonucleotides*





