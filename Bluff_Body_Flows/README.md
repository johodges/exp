# Bluff Body Flows

These data are taken from the following paper:

> T.A. Johnson and V.C. Patel. Flow past a sphere up to a Reynolds number of 300. Journal of Fluid Mechanics, 378:19–70, 1999.

The paper is not in the FDS validation test reports folder on Google Drive, and it is not in the FDS bibliography. The citation is identified from the file names (`JohnsonPatel_JFM1999`) and the commit message.

The paper is a numerical study of laminar flow past a sphere, supported by flow-visualization experiments (stated in its abstract). The three files were added by M. Vanella on Sep 13, 2018 ("Add Johnson and Patel JFM1999 streamwise velocity data behind sphere, Re=300"), together with the sphere cases in `fds/Validation/Bluff_Body_Flows`. They appear to be digitized from figures of the paper: the abscissas are irregular and carry six significant figures. Which figures they were taken from, and whether each curve is a computed or a measured result, is not recorded.

## Files

Lengths are in sphere diameters, D, and velocities in units of the free-stream velocity, U (inferred: the FDS sphere cases use D = 1 m centered at the origin and an inflow of 1 m/s, and the first abscissa, 0.503, is at the rear surface of the sphere).

- `JohnsonPatel_JFM1999_uaverage_Re300.csv`: `X`, `uave`. Time-averaged stream-wise velocity on the wake axis behind the sphere at Re = 300, 68 points from x/D = 0.50 to 14.99. The velocity is negative (reverse flow) to x/D ≈ 1.9.
- `JohnsonPatel_JFM1999_urms_Re300.csv`: `X`, `urms`. Rms of the stream-wise velocity on the wake axis at Re = 300, 81 points from x/D = 0.51 to 14.99.
- `JohnsonPatel_JFM1999_xs_Re_steady.csv`: `Re`, `xs`. Five points at Re ≈ 20, 50, 100, 150 and 200 (stored as 19.9008, 49.6685, ...), with `xs` from 0 to 1.46. From the file name this is the length of the separated region versus Reynolds number in the steady regime; its exact definition (measured from the sphere center or from its rear surface) is not recorded.

## Notes

- Every data row ends with a trailing comma, so each row has one more field than the header.
- No plotting script in `fds/Utilities/Python` reads these files, and they are not listed in `FDS_validation_dataplot_inputs.csv`.
