Here are the steps necessary to reduce linear polarimetric data
from RSS with the "Beta" version of the polsalt package. The initial reduction
to calibrated Stokes fits files is automated with the minimum amount of interaction. 
Then, a number of tools are available to re-reduce subsets of the data, plot the
results, and do higher-level analysis. If you haven't installed polsalt, follow the
[[Installation of Polsalt]] instructions, Beta version, to do so. Note the path to 
the working directory 'polsalt' in step 3.  The pipeline script "reducepoldata_sc.py"
is in the polsalt/scripts directory.

1. Unpack your data in the same format it comes from SALT such
that the raw data is inside a directory with the observing date
in YYYYMMDD format. Copy the reducepoldata_sc.py script into the directory
that contains your YYYYMMDD directories.  For example, your data might be sitting
in `20160708/raw/` (this will be used in YYYMMDD examples below, for clarity)  

### The pipeline

2. If desired (see below), copy any desired wavelength calibration database guesses
`arcdb_mm_guess.txt` or fluxcal database files `fluxdb_calsp_cn.txt` into a
`20160708/sci` directory.

3. Carry out the polarimetric pipeline analysis on your data with

```python reducepoldata_sc.py 20160708 ```

Output would be in the 20160708/sci directory, which is created if it does not already 
exist. Specifically, the pipeline steps you will see in the reducepoldata_sc script are:

3.1 imred.py.  Basic CCD image reductions include overscan subtraction, gain
correction, crosstalk correction, mosaicing.  This produces "mxgbPp.." fits files
similar to those in your SALT product directory, but with additional bad-pixel
and variance information necessary for the polarimetric reduction.  This step would
be logged in `sci/im20160708.log`.  The steps below are logged in `sci/specpol20160708.log`.

3.2 specpolwavmap.py.  For the wavelength calibration step, the data is first sorted
using header keywords into object, spectrograph configuration, 
and polarimetric configuration categories to find arcs going with each. 
For the arcs the O and E beamsplitter beams are split apart and separate 
wavecals done for each.  The `specidentify` interface will appear for you
to identify lines. We suggest doing the manual identification
for the first row and once you are happy with the solution on
that row and have saved it, the rest of the rows can be `auto-identified`. 
The `auto-identify` step works best if you have 10-15 evenly spaced lines (no close 
pairs, which often result in misidentifications).  The calibration step will occur 
twice (once for the O-beam and once for the E-beam).  The E-beam uses the O-beam 
solution as its first guess, so it usually goes quite fast.  For each arc image nn, it will 
save an `arcdb_nn_0.txt` (O beam) and `arcdb_nn_1.txt` (E beam) in the sci directory.  

Once a configuration has been successfully calibrated the first time, the either of 
these arcdb files may be copied into future sci directories (see above) before running 
the pipeline, renaming it to `arcdb_mm_guess.txt` as a wavcal guess for arc image mm.  
It will be used as a first guess in the O-beam, which will now go quite fast.  

For each spectropolarimetric image file Cosmic Ray rejection is now done (now that the 
beams are split), and a new file "wmxgbPp.." is saved, which has the beams split 
and a wavelength map plane added.

3.3 specpolextract_sc.py.  For each spectropolarimetric image, each beam is corrected for
beamsplitter distortion and saved as a "cwmxgbPp.." file.  Now, using the wavmap
plane the sky and spectrum is extracted vs wavelength and the extracted O and E 
spectra stored as a 1D "image" on a linear wavelength scale in a "ecwmxgbPp.." 
file.  The target star is nominally the brightest signal along the slit.  If a fainter
object is to be extracted, an optional "yoffo" parameter may be set in the script, 
choosing the target to be the object yoffo arcseconds from the brightest object.  The 
"dyasec" parameter, which is the extraction halfwidth, may also be adjusted, 
to avoid nearby objects.

3.4 specpolrawstokes.py.  Identifies "waveplate position pairs" (waveplate positions
4 stations apart, 45 degrees, which are taken together, and result in the linear 
polarization signal swapping between the O and E beams), and combines them into 
"raw stokes" fits files, which are basically single stokes parameters.  They are 
stored unnormalized, with an "I" plane and an "S" plane, the stokes degree of 
polarization being S/I.  The rawstokes files are named 
`<object>_<config>_h<12>_<cycle>.fits`, for instance WR113_c0_h26_02.fits for object
WR113, first configuration, waveplate position pair 2 and 6, second cycle of
waveplate pattern.

3.5 specpolfinalstokes.py.  Associates raw stokes files with an object, configuration, 
and waveplate pattern.  Combines multiple cycles and evaluates a "chi-square" for
each waveplate pair, then applies the pattern to get Q and U. For LINEAR-HI waveplate 
patterns, an additional chi-square estimate is made for each waveplate pair by 
comparing with the others.  Chi-square should be comparable to or less than 1.  For
CCD BRIGHT-FAST data, I find good chi-squared is ~0.75.  If one gets larger numbers,
see below for "data culling advice".  Now it applies polarimetric 
zero-point and waveplate efficiency and axis calibrations to give the final stokes 
parameters, which are saved as `<object>_<config>_<cycles>_stokes.fits` files, i.e. 
WR113_c0_1_stokes.fits for cycle #1, first configuration of WR113. These are again 
unnormalized stokes parameters I,Q,U, with degree of polarization being Q/I and U/I.
 
Finally, a flux calibration is applied by first finding existing fluxdb files in the
sci directory (see above), then making new fluxdb 
files from `ec` extraction files associated with CAL_SPST stars, checking 
whether the configurations match, then multiplying I,Q,U by the sensitivity curve and 
the variances by its square.  Fluxed stokes parameters are identified by FITS keyword 
"CUNIT3", and a HISTORY line is added to the header.

### Analysis scripts

The data may now be examined and further analysis planned using individual standalone
routines in the scripts directory.  Just cd to the sci directory and execute

```python script.py <scripts python command>```

(the script.py routine was copied to the sci directory by reducepoldata_sc)

4. specpolview.py
TBS


