Here are the steps necessary to reduce linear polarimetric data
from RSS with the "Beta" version of the polsalt package. The initial reduction
to calibrated Stokes fits files is automated with the minimum amount of interaction. 
Then, a number of tools are available to re-reduce subsets of the data, plot the
results, and do higher-level analysis. If you haven't installed polsalt, follow the
[[Installation of Polsalt]] instructions, Beta version, to do so. Note the path to 
the working directory 'polsalt' in step 3.  The pipeline script "reducepoldata_sc.py"
is in the polsalt/scripts directory.

#### 1. Unpack your data  
in the same format it comes from SALT such
that the raw data is inside a directory with the observing date
in YYYYMMDD format. Copy the reducepoldata_sc.py script into the directory
that contains your YYYYMMDD directories.  For example, your data might be sitting
in `20160708/raw/` (this will be used in YYYMMDD examples below, for clarity)  

#### 2.  Copy calibration database files.
If desired (see below) copy any desired wavelength calibration database guesses
`arcdb_mm_guess.txt` or fluxcal database files `calsp_cn_fluxdb.txt` into a
`20160708/sci` directory.

### The pipeline

#### 3. Carry out the polarimetric pipeline analysis on your data with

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
"CUNIT3".

### Analysis scripts

The data may now be examined and further analysis planned using individual standalone
routines in the scripts directory.  Just cd to the sci directory and execute

```python script.py <scripts python command>```

(the script.py routine was copied to the sci directory by reducepoldata_sc)

#### 4. specpolfinalstokes.py.  Data culling.

This is available as a stand-alone script so that it may be re-executed to experiment
with culling rawstokes input to improve systematic errors.  During its execution in the
pipeline, "chi-squared" estimates based on comparison of redundant data are printed out.
For multiple cycles of either LINEAR or LINEAR-HI patterns, each raw-stokes in a cycle is 
compared with the mean of the others.
 
For instance, for 3 LINEAR's:
```
  Observation: WR113_c0_123
                  culled      mean chisq  
         HW      04     26     04     26
   cycle  1:      7      3   0.83   0.79 
   cycle  2:      8      3   1.69   0.70 
   cycle  3:      3      0   1.13   0.73 
    net    :      0      0   1.21   0.74
```  
The first two columns give the number of wavelengths that were automatically culled as
uncorrected cosmic rays based on the comparison (possible whenever there are at least 3 cycles
to allow "voting").  The second two columns list the mean chi-square for each rawstokes observation
after CR culling.  Here you see that one rawstokes, the second "04", is elevated above the
expected for this readout mode.  The data may be re-reduced leaving out 04, cycle 2 via:

```python script.py specpolfinalstokes.py WR*h04_01.fits WR*h04_03.fits WR*h26*.fits```

```
  Observation: WR113_c0_13_123
                  culled      mean chisq  
         HW      04     26     04     26
   cycle  1:      8      3   0.74   0.79 
   cycle  2:      0      3   0.00   0.70 
   cycle  3:      8      0   0.66   0.73 
    net    :      8      0   0.70   0.74 
```
which now gives more expected values.  The naming of the culled result now gives which 
cycles of each rawstokes are included, since they may be different.

For LINEAR-HI, even one cycle has redundancy, and each rawstokes may be compared with
two of the others, for instance:  
```
  Observation: WR30_c0_1  
   Wavelengths flagged bad by linhi Chisq:    25  

            HW   0  4    1  5    2  6    3  7    
   Chisq/dof:    0.89    1.23    1.08    0.72  
```
Culling the 15 rawstokes:

```python script.py specpolfinalstokes.py WR*h04*.fits WR*h26*.fits WR*h37*.fits```
```
  Observation: WR30_c0_1__1_1  
   Wavelengths flagged bad by linhi Chisq:    16  

            HW   0  4    1  5    2  6    3  7    
   Chisq/dof:    0.73    0.00    0.73    0.73   
```
(All the chi-squares are now the same since only 3 different rawstokes are available.)
The naming shows that the second rawstokes in the pattern, 15, is not used.

#### 5. specpolview.py.  Text and plot output of optionally binned data.
  
```   python script.py specpolview.py <*stokes.fits files> save='' bin=unbin ```

If more than one stokes file is listed, results will be overplotted, but an individual
text output file for each is output.

save option:

    default: the mean polarization result as seen in the spepolfinalstokes output is printed.

    text: A text file, labeled <stokesfile name>_<bin>.txt is saved, containing columns
        Wavelen Intensity/Flambda  % Q  % U  % Q Err  % U Err  % P  PA   % P Err  PA  Err

    plot: A pdf plot file (also displayed) is saved, with three plots, intensity or Flambda,
        % degree of polarization, and PA in degrees.  An input is requested for optional scaling:

        Optional scale (bottom-top, comma sep):

        for instance, "80,180,2,3" plots PA between 80 and 100 degrees, and polarization 2-3%.
            Any values not given (though still comma separated) will be autoscaled.

bin option: (default unbinned)
    
    nnA: nn Angstrom bins

    f.f%: binned to given % error

    if either of these are succeeded by "errors", the plot will have polarization error bars

So, for instance

```       python script.py specpolview.py WR113_c0_13_123_stokes.fits bin=20Aerrors save=textplot```

#### 6. specpolflux.py.  Do flux-calibration step.

```python script.py specpolflux.py <*stokes.fits>```

Looks in the current directory for flux standard data and creates a fluxdb file, then
looks in the current directory for fluxdb configurations that match the listed stokes files,
and applies the flux calibrations to them.

#### 7. specpolfilter.py.  Compute synthetic filter polarization results for listed filters

```python script.py specpolfilter.py <filters> <*stokes.fits>```

For instance

```python script.py specpolfilter.py B V R WR113_c0_13_123_stokes.fits```
```
WR113_c0_13_123_stokes.fits
Filter     Q      Err         U      Err     
   B   -2.5559  0.0046     0.0563  0.0039  
   V   -2.6290  0.0024    -0.0162  0.0020  
   R   -2.5217  0.0019    -0.0305  0.0015  
```
	

##Title

###Place 1

Hello, this is some text to fill in this, [here](#place-2), is a link to the second place.
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
Stuff  
  
###Place 2

Place one has the fun times of linking here, but I can also link back [here](#place-1).
