[Unpack your data](#1)  
[Copy calibration database files](#2)  
[Carry out the polarimetric pipeline analysis](#3)  
[Recalibrate old PG0900 data](#4)  
[Analysis scripts](#5)  
[PG0900 Calibration performance](#6)  
[Release Notes](#release)

Here are the steps necessary to reduce linear polarimetric data
from RSS with the "Gamma" version of the polsalt package. The initial reduction
to calibrated Stokes fits files is automated with the minimum amount of interaction.
Then, a number of tools are available to re-reduce subsets of the data, plot the
results, and do higher-level analysis. If you haven't installed polsalt, follow the
[[Installation of Polsalt]] instructions, Gamma version, to do so. Note the path to
the working directory 'polsalt' in step 3.  The pipeline script "reducepoldata_gamma.py"
is in the polsalt/scripts directory.

<a name="1">

#### 1. Unpack your data
in the same format it comes from SALT such
that the raw data is inside a directory with the observing date
in YYYYMMDD format. Copy the reducepoldata_gamma.py script into the directory
that contains your YYYYMMDD directories.  For example, your data might be sitting
in `20240417/raw/` (this will be used in YYYMMDD examples below, for clarity)

<a name="2">

#### 2. Copy calibration database files.
If desired (see below) copy any desired wavelength calibration database guesses
`arcdb_mm_guess.txt` or fluxcal database files `fluxdb_calsp_cn.txt` into a
`20240417/sci_gamma` directory.

### The pipeline

<a name="3">

#### 3. Carry out the polarimetric pipeline analysis on your data with

```python reducepoldata_gamma.py 20240417 ```

Output would be in the 20240417/sci_gamma directory, which is created if it does not already
exist. Specifically, the pipeline steps you will see in the reducepoldata_gamma script are:

3.1 imred.py.  Basic CCD image reductions include overscan subtraction, gain
correction, crosstalk correction, mosaicing.  This produces "mxgbPp.." fits files
similar to those in your SALT product directory, but with additional bad-pixel
and variance information necessary for the polarimetric reduction.  This step would
be logged in `sci_gamma/im20240417.log`.  The steps below are logged in `sci_gamma/specpol20240417.log`.

3.2 specpolwavmap.py.  For the wavelength calibration step, the data is first sorted
using header keywords into object, spectrograph configuration, and polarimetric
configuration categories to find arcs going with each. For the arcs the O (bottom) and E
(top) beamsplitter beams are split apart and separate wavecals done for each.  The
`specidentify` interface will appear for you to identify lines. We suggest doing the
manual identification for the first row and once you are happy with the solution on
that row and have saved it, the rest of the rows can be `auto-identified`.
The `auto-identify` step works best if you have 10-15 evenly spaced lines (no close
pairs, which often result in misidentifications).  The calibration step will occur
twice (once for the O-beam and once for the E-beam).  The E-beam uses the O-beam
solution as its first guess, so it usually goes quite fast.  For each arc image nn, it will
save an `arcdb_nn_0.txt` (O beam) and `arcdb_nn_1.txt` (E beam) in the sci directory. The
rms relative variation of wavelength along the slit is printed out.  It should not be
significantly larger than about .015%, which is the value expected from the spectral
curvature.  If it is larger than 0.05%, a fallback wavmap which has no curvature is used,
to avoid spoiling the sky line subtraction.

Once a configuration has been successfully calibrated the first time, either of
these arcdb files may be copied into future sci directories (see above) before running
the pipeline, renaming it to `arcdb_mm_guess.txt` as a wavcal guess for arc image mm.
It will be used as a first guess in the O-beam, which will now go quite fast.

For each spectropolarimetric image file Cosmic Ray rejection is now done (now that the
beams are split), and a new file "wmxgbpP.." is saved, which has the beams split
and a wavelength map plane added.  We typically see about 25 CRs/sec of exposure.

3.3 specpolextract_sc.py.  For each spectropolarimetric image, each beam is corrected for
beamsplitter distortion and tilt using the brightest spectrum in the image and saved as a
"cwmxgbPp.." file.  Now, using the wavmap
plane, the sky and spectrum is extracted vs wavelength and the extracted O and E
spectra stored as a 1D "image" on a linear wavelength scale in a "ecwmxgbpP.."
file.  The science object is the brightest signal within a "locate" window along the slit.  The
default locate window is the whole slit: (-120,120) arcsec, but it may be
changed in the reducepoldata_sc script, if desired.  The object spectrum is then extracted
from an "extract" window centered on the brightest object in the "locate" window. The
"extract" window parameter may also be adjusted, to avoid nearby objects.  We suggest
leaving the default 10 arcsec extract window for the 300-line grating, to avoid the second
order spectrum.  For the other gratings, the extraction window may be adjusted to avoid
neighboring objects or to allow for good or poor seeing.

3.4 specpolrawstokes.py.  Identifies "waveplate position pairs" (waveplate positions
4 stations apart, 45 degrees, which are taken together, and result in the linear
polarization signal swapping between the O and E beams), and combines them into
"raw stokes" fits files, which are basically single stokes parameters.  They are
stored unnormalized, with an "I" plane and an "S" plane, the stokes degree of
polarization being S/I.  The rawstokes files are named
`<object>_<config>_h<12>_<cycle>.fits`, for instance WR031_c0_h26_02.fits for object
WR031, first configuration, waveplate position pair 2 and 6, second cycle of
waveplate pattern.

3.5 polfinalstokes.py.  Associates raw stokes files with an object, configuration,
and waveplate pattern.  First, a summary of the calibration files is printed:
```
  PA type: Equatorial
  PolCal Model: 20231221
  Heffcal: Moving Baffle OK
  Heffcal: RSSpol_Heff_PG0900_20061030_v01.txt
  Heffcal: poleff/et21b_moon0 c0,cy1,cx1_shtrcor_qucor_pacor 20241015
  Heffcal: pacor    20250217_pacalcorrect.txt
  TelPolZeropoint: RSSpol_Linear_TelZeropoint_20061030_v01.txt
  PAZeropoint: RSSpol_Linear_PAZeropoint.txt 20180410_v01 120.0
```
This also goes in the fits header HISTORY of the result. A summary of the track information
for each rawstokes is then printed out, mainly for debugging purposes in case there are
problems with the track illumination correction for the PG0900 advanced calibration.
Multiple cycles are combined, culling spikes, evaluating a "sys %err" and a "chi-square"
for each waveplate pair:
```
                culled      sys %err      mean chisq      pair f21
         HW    04   26      04      26      04    26        04      26
   cycle  1:    8    9   0.089  -0.055    1.03  1.10     1.137   1.072
   cycle  2:   13    3  -0.009   0.016    1.13  1.08     0.929   0.972
   cycle  3:    3    5  -0.080   0.040    1.23  1.32     1.096   1.036
    net    :    0    0   0.040   0.023    1.13  1.16

  Estimated sys %error: 0.033%
  Mean Chisq:           1.15
  Resid cal PA ripple:  0.199 +/-  0.054 deg
```
For LINEAR-HI waveplate patterns, an additional chi-square estimate is made for each
waveplate pair by comparing with the others.  "sys %err" should be within +/-0.1% and
Chi-square should be comparable to 1 (less than 2-3).  If one gets significantly larger numbers,
see below for "data culling advice".

Now it evaluates the full pattern to get Q and U, and applies the polarimetric
zero-point and the waveplate efficiency and axis calibrations to give the final stokes
parameters, which are saved as `<object>_<cycles>_stokes.fits` files, i.e.
WR031_123_stokes.fits for cycles #1-3, of WR031. These are again
unnormalized stokes parameters I,Q,U, with degree of polarization being Q/I and U/I.

Finally, a flux calibration is applied by first finding existing fluxdb files in the
sci directory:
```
    Existing Fluxdb:
 no  OBJECT  DATE-OBS  GRATING GR-ANGLE CAMANG
--- ------- ---------- ------- -------- ------
  1 HILT600 2022-03-17  PG0900   15.125  30.25

    WR031_123_stokes.fits Fluxcal:
    1 2022-03-17 fluxdb_HILT600_c1.txt
```
then making new fluxdb files from `ec` extraction files
associated with CAL_SPST stars, checking whether the configurations match, then
multiplying I,Q,U by the sensitivity curve and the variances by its square.  Fluxed
stokes parameters are identified by FITS keyword "CUNIT3".  A flux- (or intensity-, if
not fluxed) mean polarization and its errors are finally printed out:
```
 CATID  Tgt  Wave1   Wave2        %Q        %U   %Q_Err  %U_Err     %P       PA    %P_Err   PA_Err   Chisq Wavs Culls
00000    0  4209.0  7271.0     1.4806   -2.4814  0.0025  0.0024   2.8896  150.412  0.0025    0.023     1.15  2943   41
```

<a name="4">

### Recalibrate old PG0900 data

The Gamma release provides a new calibration capability for the PG0900 grating which
allows for sensitivity to the waveplate response to pupil illumination changes over
a track. This has been found to be the largest contributor to the remaining calibration
uncertainty.  Data reduced under the Beta version may be recalibrated using the following tool.
It may be run for single observations or for a mass recalibration over many observations.

#### 4. scirecal.py.

This is available as a stand-alone script in the scripts directory (You should put this directory in your
PATH).  It may be run in any directory, but the results will be
put under the date(s) specified.  The data to be recalibrated may be specified either as fits files on
the command line (separated by commas, if more than one) or by a text file listing the files.

scirecal.py WR031_files.txt
-or-
scirecal.py 20240417/sci/WR031_c0_123_stokes.fits

A log and the recalibrated raw and final stokes fits files will be placed in a sci_gamma
directory under the date(s).  If that directory already exists, the user will be asked if it is ok to
overwrite data there (to allow for recals of other objects).  The above example follows:

```
 dateobs   scifile                  newfile                       obsaccPA   err   newaccPA   err
 20240417 WR031_c0_123_stokes.fits     WR031_123_stokes.fits   0.287   0.049     0.199   0.054

 mean accPA median    rms     std
 oldcal     0.287    0.287    0.000
 newcal     0.199    0.199    0.000
```

The "accPA" outputs list the assessed PA calibration accuracy (see Calibration Performance below)
in degrees for the old ("obs") and new calibration for the observation date(s) and the mean at
the end lists the mean over all recaled observations and the standard deviation among the
observations.

<a name="5">

### Analysis scripts

The data may now be examined and further analysis planned using individual standalone
routines in the scripts directory.  (You should put this directory in your PATH).
Just cd to the sci_gamma directory and execute

```<scripts python command>```

#### 5. polfinalstokes.py.  Data culling advice.

This is available as a stand-alone script so that it may be re-executed to experiment
with culling rawstokes input to improve systematic errors.  As noted above, During its
execution in the pipeline, "Syserr" and "chi-square" estimates based on comparison of
redundant data are printed out.  For multiple cycles of either LINEAR or LINEAR-HI
patterns, each raw-stokesin a cycle is compared with the mean of the others.

Here, for instance, for 3 LINEAR's from a problematic observation of WR097 on 20220715:

```
                culled      sys %err      mean chisq      pair f21
         HW    04   26      04      26      04    26        04      26
   cycle  1:    8    7   0.052  -0.018    0.61  1.13     4.729   1.173
   cycle  2:    0    6  -0.033   0.005   353.60  1.65     1.227   0.835
   cycle  3:    0    9  -0.018   0.013    1.50  0.94     1.274   0.845
    net    :    0    0   0.021   0.007   118.57  1.24

  Estimated sys %error: 0.016%
  Mean Chisq:          59.91
  Resid cal PA ripple:  0.256 +/-  0.055 deg

    WR097_123_stokes.fits Stokes I,Q,U
```
The first two columns give the number of wavelengths that were automatically culled as
uncorrected cosmic rays based on the comparison (possible whenever there are at least 3 cycles
to allow "voting").  The second two columns give the deviation of the mean, which is an
estimate of the systematic polarization baseline fluctuation, likely due to imperfect
repeatability of the waveplate angle.  The third two columns list the mean chi-square for
each rawstokes observation compared to the others after CR culling, whihc should be near 1.
The last columns give the flux ratio of the two members of a waveplate position pair, which
should also be near 1. The last line is the "net" over the three cycles.  These data exhibit
a problem: mean chisq is very high, and the pair ratio for cycle 1 HW04 is far from 1.
A look at he image sverifies that the signal for the first image was very low, likely due to a
cloud.  This ruins the chisq comparison, which accounts for the large apparent chisq for cycle 2.
This problem is remedied by rerun polfinalstokes leaving out the first image:

```polfinalstokes.py WR097*h04_0[2-3]*.fits WR097*h26*.fits```

```
                culled      sys %err      mean chisq      pair f21
         HW    04   26      04      26      04    26        04      26
   cycle  1:    0    6   0.000   0.003    0.00  1.14     0.000   1.173
   cycle  2:    2    6  -0.017  -0.006    2.59  1.63     1.227   0.835
   cycle  3:    2    8   0.016   0.003    0.72  0.95     1.274   0.845
    net    :    2    0   0.012   0.002    1.65  1.24

  Estimated sys %error: 0.008%
  Mean Chisq:           1.45
  Resid cal PA ripple:  0.249 +/-  0.049 deg

    WR097_23_123_stokes.fits Stokes I,Q,U
```
which now gives an improved chisq and systematic error.  The naming of the culled result now
gives  which cycles of each rawstokes are included, since they may be different.

#### 6. polcycles_assess.py.  Reduce multiple-cycle observation, cycle-by-cycle,

```   polcycles_assess.py <*stokes.fits files> <options> ```

TBS

#### 7. specpolview.py.  Text and plot output of optionally binned data.

```   specpolview.py <*stokes.fits files> <options> ```

If more than one stokes file is listed, results will be overplotted, but an individual
text output file for each is output.

**General options**

* save=
  *default*: the mean polarization result as seen in the specpolfinalstokes output is printed.

  *text*: A text file, labeled `<stokesfile name>_<bin>.txt` is saved, containing columns with binned data:
  ``` Wavelen Intensity/Flambda  % Q  % U  % Q Err  % U Err  % P  PA   % P Err  PA  Err```

  *plot*: A pdf plot file (also displayed) is saved, with three plots, intensity or Flambda (unbinned),
and two polarization plots (binned), depending on the "type" option below (default %P and PA). An input
is requested for optional yscaling of the polarization plots, followed by optional wavelength scaling of all:
  ```Optional scale (bottom-top, comma sep):```

  for instance, "80,180,2,3,4500,5000" plots PA between 80 and 100 degrees, and polarization 2-3%, for
wavelengths between 4500 and 5000 Angstroms.  Any values not given (though still comma separated)
will be autoscaled.

  *textplot*: both *text* and *plot*

* bin=
  *unbin*: (default)

  *nnA*: nn Angstrom bins

  *f.f%*: binned to given % error

**Plot options**  These do not effect the text output:

* type=
  Note: the case is significant: upper case is unnormalized, and lower case is normalized
to I (in % or deg).  Coming soon: polarized flux IPt and IQU.

  *Ipt* (default): plots intensity or flux, % P, and PA (deg)

  *Iqu*: plots intensity or flux, % Q, and % U.  Asks for an optional non zero PA zeropoint,
so that Q corresponds to that PA.

* errors= *False* (default) or *True*

  if *True*, error bars are plotted.

* connect=
  *default* polarization points are plotted, connected by lines.

  *hist*: if binned, the bins are shown histogram-style.

So, for instance

```specpolview.py WR031_123_stokes.fits bin=20A errors=True connect=hist save=textplot```

#### 8. specpolflux.py.  Do flux-calibration step.

```specpolflux.py <*stokes.fits>```

Looks in the current directory for flux standard data and creates a fluxdb file, then
looks in the current directory for fluxdb configurations that match the listed stokes files,
and applies the flux calibrations to them.

#### 9. specpolfilter.py.  Compute synthetic filter polarization results for listed filters.

```specpolfilter.py <filters> <*stokes.fits>```

U, B, and V are the Johnson filter curves from the SALTICAM filters directory. R,I are the
Cousins filter curves.  One may also list the name(s) of text files in the CWD with lines
listing wavelength and filter throughput.  The results give the polarization weighted by
the filter throughput and the flux (or intensity, if not fluxed).

```python script.py specpolfilter.py B V R WR113_c0_13_123_stokes.fits```
```
WR113_c0_13_123_stokes.fits
Filter     Q      Err         U      Err
   B   -2.5559  0.0046     0.0563  0.0039
   V   -2.6290  0.0024    -0.0162  0.0020
   R   -2.5217  0.0019    -0.0305  0.0015
```

<a name="6">

### PG0900 Calibration Performance

The RSS spectropolarimetric calibration has been improved, starting with the PG0900 grating,
by modelling the effect of the changing illumination of the RSS pupil during the SALT track.
This is important for RSS because the waveplate is not in the collimated beam, so that
the incidence angle on different parts of the waveplate varies with time over the track.
See the wiki entry "The SPIE paper" for details of the modelling.  This modelling is not
perfect, however, because of two effects that are not yet included: slit width, and a dependence
on polarimetric position angle.  The calibration precision (repeatability) and accuracy are
most easily seen through an effect known as the "PA ripple".  This PA wavelength dependence is
not seen in science data, so it measures calibration accuracy, and its repeatability between
cycles measures precision. See "accPA" in scirecal above, and "Resid cal PA ripple" in the
polfinalstokes printouts. Calibration performance is best seen in long integrations on
polarimetric standards, which have the best polarization signal-to-noise of any of our
observations.  Figure 1 shows the typical comparison between the old ("beta") calibration
and the new one for a HD298383 observation, narrow slit.

|<img src="https://github.com/user-attachments/assets/e367378b-b29e-43d7-b299-ca64053f7a03" alt="wiki_fig1" width="450" height="450">|
|:--:|
| Fig 1: Compares old and new calibration for HD298383, narrow slit                               |

The main improvement is in the PA ripple, with a smaller change for % P.  Figure 2 shows a
new-calibration comparison between the above narrow-slit (1.25 arcsec) observation and a wide
slit observation (3 arcsec) for HD298383.

| <img src="https://github.com/user-attachments/assets/bf7d3a3e-ecb9-4386-8e03-a3c3bb844093" alt="wiki_fig2" width="450" height="450"> |
|:--:|
| Fig 2: Compares the new calibration for a narrow and wide slit observation of HD298383          |

The remaining PA ripple is improved in the wide slit.  Figure 3 compares the standard Hiltner 652 with telPA set to be 0 and optimal, 90 deg from the polarization PA.  Figure 3 also shows the VLT FORS2 mean result for Hiltner 652.

| <img src="https://github.com/user-attachments/assets/fcdad9ea-04e9-4c21-a5d6-a66a98a85dec" alt="wiki_fig3" width="450" height="450"> |
|:--:|
| Fig 3: Compares the new calibration for standard Hiltner 652 with telPA set to be 0 and optimal, 90 deg from the polarization PA. The VLT FORS2 mean result for Hiltner 652 is also shown. |

The small amount of PA ripple for telPA 0 is removed in the optimal PA result.  The comparison
with VLT is the ultimate measure of accuracy (between SALT and VLT).  There is a 0.6 deg PA offset
between the two, though for the three standards that have been reduced this way there is a standard
deviation of the offset of 0.5 deg, so this is not yet considered significant.  There is also a
small shape difference in % P, in the sense that SALT drops off by about 0.13% (3 parts in 100)
at the ends.  This systematic offset is a subject for future investigation.  In summary, the very
best calibration results will be obtained through a wide slit and with telPA set to be 90 deg
different from the polarization PA.


<a name="release">



### Release Notes

**20250317**

   - enable PG0700 reductions with beta calibration
   - implement gamma track-dependent calibration for PG0900 grating
