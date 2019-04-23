## 23 April 2018: Visualisation Meeting

### Current Status

The Real vs Imaginary plot currently being plotted on a grid, whose axes are ANTENNA1 and ANTENNA2, and each "cell" of the grid, corresponds to a single baseline of the data and contains a real vs imaginary plot of this baseline. It also included some ellipses showing $\sigma$,  $2\sigma$ and $3\sigma$.

This poses challenges :
 - For a large number of baselines, the plot becomes too **busy**  and bulky to render on the web-browser.
 - Given that for 16 antennas there are already 120 baselines, the plots are too many and too small to be seen clearly because they are being datashaded making infinitely small and vague for the "Not so large" data.
 
A **wrong** approach  was taken and therefore steps to correct it are as follows :

### To Do

The current plot should be divided into 2 plots:

1. One plot showing the mean and standard deviation $\sigma$ of **each baseline** for all the time and frequency. 
2. The second plot conforms to the specs:
     - Chunk amplitude vs phase plot into frequency and time bins.
     - Is User to specify bin_size/ number of bins for time and frequency  chunking?
     - Have a Time-frequency grid plot of n_time_bins x n_frequency_bins
     - For **each** of the **bins**, plot amplitude vs phase
     - Show the  $\sigma$,  $2\sigma$ and $3\sigma$ on the plot for each of the chunks.
     - Field should remain specifiable in the commandline.
      