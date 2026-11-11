# Building a quantification profile

## 1. Introduction

The **quantification profile** configures the complete processing
workflow, from spectrum preprocessing to peak identification and
integration, and finally the quantification of the targeted chemical
compounds in a sample.

The profile depends in particular on:

-   Sample type (e.g. red wine or white wine).
-   NMR pulse sequence (e.g. ZGPR or NOESY).
-   NMR field strength (e.g. 400 or 500 MHz).

To build a profile, identify the signals associated with the target
compounds in representative sample spectra, then define the
corresponding regions of interest to be deconvoluted. Whenever possible,
choose compound-specific signals that do not completely overlap with
signals from other compounds (see [Peak
quantification](#6-peak-quantification)).

A complete profile contains four sections:

-   **`preprocess`**: transforms the FID into the frequency domain
    (ppm).
-   **`fitting`**: defines the regions of interest and their
    peak-deconvolution settings.
-   **`quantif`**: describes how target compounds are identified in the
    deconvoluted regions, using peak patterns or assignment rules.
-   **`compound`**: provides the molar mass (MW) of each target
    compound.

![Example of a complete quantification
profile](https://github.com/user-attachments/assets/e64a6614-fa5a-4f00-abdc-042d2e428255)

The profile file must be in **TSV (Tab-Separated Values)** format. Lines
beginning with `#` are ignored. For readability, each section should
therefore include a comment line describing its columns.

### 1.1. General recommendations

It is strongly recommended to build and test a profile using a complete
set of NMR spectra or, when this is not available, a dataset
representative of the samples that will actually be processed. The
dataset should cover the expected variability, including:

-   baseline variations;
-   potentially large chemical-shift variations;
-   partial or substantial peak overlap.

Using representative spectra helps produce a more robust quantification
profile.

### 1.2. Recommended complementary tool: NMRProcFlow

The online tool [NMRProcFlow](https://nmrprocflow.org/) is strongly
recommended as a complementary tool when developing and checking a
quantification profile. As described in the [Complementary tool
documentation](https://github.com/djacob65/RnmrQuant1D/wiki/6%E2%80%90Complementary-tool),
both **NMRProcFlow** and **RnmrQuant1D** use the [Rnmr1D
package](https://github.com/inra/Rnmr1D) for NMR spectrum processing,
particularly preprocessing operations such as phasing (FID to 1r),
baseline correction and calibration. NMRProcFlow can make it easier to
inspect spectra and identify or verify suitable peak models and
assignment rules.

<br>

## 2. Spectra preprocessing

The **preprocessing** step transforms the FID into the frequency domain
(ppm). It is important that this step produces correctly phased spectra
automatically, thereby limiting operator-dependent bias.

![Illustration of spectral
phasing](https://github.com/user-attachments/assets/e92c92e3-68af-4955-84e6-ccca33f731af)

To improve zero-order phasing:

-   the average value around the TMSP signal (1) should be as close as
    possible to zero; this is controlled by the `MVPZTSP` parameter;
-   the average value near zero (2), over a fixed spectral width, should
    also be as close as possible to zero; this is controlled by
    `DHZPZRANGE`.

### 2.1. The `preprocess` section

The `preprocess` section defines spectrum preprocessing and must contain
**exactly one data line**.

![Example of the preprocess
section](https://github.com/user-attachments/assets/9e83b62c-599b-4caf-9b82-36c394e8bace)

-   The first column must contain the keyword **`preprocess`**.
-   **`LB`**: line broadening applied to the FID.
-   **`ZFFAC`**: zero-filling factor. For example, `2` doubles the FID
    length by adding zeros; `4` corresponds to a fourfold length.
-   **`TSPPHC`**: phasing settings, consisting of two comma-separated
    values:
    -   `MVPZTSP`: improves zero-order phasing by cancelling the average
        value around the TMSP signal.
    -   `DHZPZRANGE`: specifies the spectral width, in Hz after the TMSP
        signal, over which the average should be zero.
-   **`CALIBRATION`**: optional spectrum calibration. Once applied, all
    ppm values used in the rest of the profile refer to the calibrated
    scale. The setting consists of four comma-separated values:
    `ppm1,ppm2,ppm0,shape`. The first two values delimit the ppm range
    containing the signal(s) used for calibration; the third is the new
    ppm value; and the fourth specifies the signal shape: `s` for a
    singlet or `d` for a doublet. For a doublet, its central ppm value
    is placed at `ppm0`.

<br>

## 3. Peak fitting

The **peak-fitting** step deconvolutes each selected region of interest
to obtain a model for every peak in that region. It includes peak
picking, filtering, baseline correction and fitting of the peak models.

### 3.1. Peak model

The peak model is a **pseudo-Voigt** function, defined as the weighted
sum of a Lorentzian and a Gaussian component.

<img width="1121" height="494" alt="image" src="https://github.com/user-attachments/assets/74e60136-4e07-472f-bf14-c3b5241915ad" />

The model and its asymmetry parameter are also discussed by A. L.
Stancik and E. B. Brauns (2008), *Vibrational Spectroscopy*,
[doi:10.1016/j.vibspec.2008.02.009](https://doi.org/10.1016/j.vibspec.2008.02.009).

Two fitting parameters set limits on the peak models:

-   **`asym`**: maximum absolute asymmetry coefficient. A value of `50`
    allows only weak asymmetry, whereas `2500` allows much stronger
    asymmetry. For ZGPR sequences, `50` can be used. For NOESY
    sequences, higher values may be appropriate, particularly in regions
    where presaturation may have altered the signals.
-   **`etamin`**: minimum Lorentzian contribution in the optimized
    pseudo-Voigt model. A value of `1` gives a purely Lorentzian model.
    For ZGPR sequences, `0.85` (85% Lorentzian contribution) can be
    used. For NOESY sequences, lower values, for example `0.65`, may be
    appropriate, particularly in regions where presaturation may have
    altered the signals.

### 3.2. Peak picking

Decomposing a spectrum into a sum of model signals requires determining
the number and positions of the peaks. Peak fitting is therefore
preceded by **peak picking**, which uses two approaches:

1.  **Maxima method (A):** detects the maximum of each peak.
2.  **Minima method (B):** identifies negative peaks in the second
    derivative.

Both methods apply constraints to the candidate peaks, as illustrated
below. In practice, the maxima method is used first, and the list of
peaks is then completed using the minima method.

<img width="982" height="593" alt="Peak-picking constraints: maxima and minima methods" src="https://github.com/user-attachments/assets/f34900bf-7879-45b5-8340-0e95c7f49294" />

### 3.3. Filtering before peak picking

Before peak picking, spectra must be filtered to limit the effect of
noise. Filtering must be gentle enough to preserve the shoulders of
overlapping peaks while remaining effective at removing white noise. The
appropriate filter depends on the signal-to-noise ratio (SNR) and on the
degree of peak overlap.

Four values are available for the **`filters`** parameter:

 Value | Filtering method     | Recommendations
 --- | --- | ---
 `0` | No filtering         | Use when filtering is not required.
 `1` | Daubechies wavelet filtering  | Preferred when the SNR is not too low. It removes white noise while generally preserving shoulders of overlapping peaks.
 `2` | Combination of wavelet and  Savitzky--Golay filtering | Provides stronger smoothing. It can be useful at low SNR to avoid fitting noise as peaks, but may mask shoulders in strongly overlapping signals.
 `3` | Savitzky--Golay filtering only | Use for very noisy regions when the peaks of interest are known not to overlap. Its stronger smoothing can remove shoulders and merge overlapping peaks.


Wavelet filtering is based on [Daubechies
wavelets](https://en.wikipedia.org/wiki/Daubechies_wavelet).
Savitzky--Golay filtering is described
[here](https://en.wikipedia.org/wiki/Savitzky%E2%80%93Golay_filter).

![Example of a noisy spectral
region](https://github.com/user-attachments/assets/f996df0b-3add-4095-841a-c31f9981712f)

In the illustrated example, peak picking after wavelet filtering
(`filters=1`) detects three peaks, whereas peak picking after
Savitzky--Golay filtering (`filters=3`) detects only one, as expected
for this example.

### 3.4. Baseline correction

Peak fitting is preceded by baseline correction, controlled by the
**`qbl`** parameter. Two approaches are available in RnmrQuant1D and can
be combined:

-   **`obl`**: estimates the baseline using a polynomial of the
    specified order. The polynomial baseline is added to the peak models
    in the region and optimized simultaneously with them. This approach
    should be reserved for regions located at the foot of a large peak,
    when only part of that peak's foot is included in the region. An
    order between 6 and 12 may be used in such cases; `obl=0` means that
    no polynomial baseline is added.
-   **`qbl`**: estimates the baseline using one of the following
    methods:
    -   `0`: no baseline correction;
    -   `1`: the method called **qNMR** in NMRProcFlow;
    -   any value other than `0` or `1`: the **airPLS** method (called
        **local** in NMRProcFlow), with polynomial order 2 and a
        correction level corresponding to the specified value.

When the baseline is relatively flat, the **qNMR** method should be
preferred whenever possible. The airPLS method can also be used, but
with a low correction level (for example, `0.5`).

Conversely, when the baseline shows undulations or exponential rises or
falls at one or both ends of the region, **airPLS** should be preferred,
with an appropriate correction level (for example, `1`, `2` or `3`). The
same recommendation applies when signals from lipids or macromolecules
are suspected.

<img width="1587" height="486" alt="image" src="https://github.com/user-attachments/assets/0a263154-7473-4e7c-a264-1959b391e4ff" />

The figure illustrates how the selected correction level affects the
estimated baseline and the resulting model. The correction should be
adapted to the shape of the baseline rather than increased
unnecessarily.

### 3.5. Selecting regions of interest

The **regions of interest** (columns `PPM1` and `PPM2`) should be as
narrow as possible, while ensuring that both ends lie on the baseline
and do not cut through any peak. Baseline correction is performed within
each selected region under the assumption that its endpoints belong to
the baseline.

![Example of a deconvoluted region of
interest](https://github.com/user-attachments/assets/7cc87312-706b-40f5-9f37-850b26156611)

In this example, the model spectrum (blue) overlaps the original
spectrum (orange); the residual signal is shown in pink.

### 3.6. The `fitting` section

The `fitting` section defines the regions to be deconvoluted. It can
contain several data lines, with **nine columns per line**.

![Example of the fitting
section](https://github.com/user-attachments/assets/5b3cf31d-f5e6-4376-bc99-f94587cc0f1c)

-   The first column must contain the keyword **`fitting`**.
-   **`PPM1`** and **`PPM2`** define the boundaries of the region to be
    deconvoluted.
-   **`obl`** sets the order of the polynomial baseline included in the
    model being optimized. A value of `0` means that no polynomial
    baseline is added. Use this parameter for regions at the foot of
    large peaks; an order between 6 and 12 may be used in such cases.
-   **`qbl`** selects the baseline correction method described in
    [Section 3.4](#34-baseline-correction).
-   **`asym`** sets the maximum peak asymmetry.
-   **`etamin`** sets the minimum Lorentzian contribution in the
    pseudo-Voigt model.
-   **`filters`** selects the filtering method applied before peak
    picking.
-   **`addpeaks`** indicates whether additional peaks should be added to
    fill "holes", typically in regions with strongly overlapping peaks.
-   **`zone`** must correspond to a quantification zone defined in the
    `quantif` section.

<br>

## 4. Peak quantification

Once a region of interest has been deconvoluted, the peaks in that
region can be searched to identify the target compound or compounds.

### 4.1. Important limitations and recommendations

**A fitted peak is not necessarily a physically distinct resonance.**
The fitting procedure mathematically optimizes the sum of the modelled
peaks to match the observed spectrum as closely as possible. This does
not guarantee that every fitted peak corresponds to a physically real
signal or to a specific compound. For example, two peaks of similar
intensity that overlap so strongly that they are almost
indistinguishable may be represented after deconvolution by two strongly
asymmetric peaks, while still producing an almost perfect fit.

For reliable identification and quantification:

-   Prefer resonances that are not completely overlapped by signals from
    other compounds.
-   If overlap cannot be avoided, the target compound's peaks should be
    significantly more intense than neighbouring peaks to allow reliable
    discrimination.
-   Avoid target peaks that are too weak at the foot of a large peak,
    since they may not be deconvoluted accurately.
-   Ensure that peak intensities are compatible with the required limit
    of quantification (LOQ).

![Example of a region of interest with target compounds
identified](https://github.com/user-attachments/assets/8e9432fd-6cfe-44f1-a738-ca11c5b613c3)

In the example, galacturonic acid is clearly identified and should
therefore be quantified accurately. Xylose is a borderline case because
its peaks are only slightly more intense than neighbouring peaks. The
case of alpha-glucose is intermediate: although it is correctly
identified, quantification precision better than 5% cannot be
guaranteed. Nevertheless, its quantification is expected to be
significantly better than with a bucketing approach.

### 4.2. Identification strategy: location, patterns and rules

The search first uses the location of the target compound and then
either a peak **pattern** or an assignment **rule** to discriminate the
relevant peak or peaks from the other peaks in the region.

The main parameters are:

-   **`P1` and `P2`**: depending on the selected pattern or rule, these
    define either a search interval or the central ppm position and
    coupling constant.
    -   **Location:** for pattern `b` and rules `r1`, `r2`, `r6`, `r7`
        and `r8`, `P1=ppm1` and `P2=ppm2` define the search interval.
    -   **Characterization:** for patterns `d`, `t`, `q`, `dd`, `m`,
        `m2` and rules `r3`, `r4` and `r5`, `P1=ppm0` gives the central
        ppm value and `P2=J` (or `J1,J2`) gives the coupling value(s).
-   **`P3`**: contains secondary parameters, separated by commas, that
    help discriminate the target peaks from other peaks.
-   **`criterion`**: specifies which properties are considered when
    matching a pattern or rule. The four possible values are described
    in [Section 4.4](#44-identification-criterion).

### 4.3. Patterns and rules for peak assignment

The following table describes the patterns and rules and the meanings of
`P1`, `P2` and `P3`. Optional parameters are shown in angle brackets.

Pattern/Rule | Description | P1 | P2 | P3 
--- | --- | --- | --- |---
b | Find 'nbpeaks' peaks in the ppm range ppm1,ppm2. nbpeaks=0 means all peaks. The optional parameter 'ratioPN' (5 as the default) specifies a limit for peak intensities given as peak-to-noise ratio. | ppm1 | ppm2 | nbpeaks,\<ratioPN\>
s | Find a singulet with the central value at ppm0 within the dppm tolerance,  at the specified rank | ppm0 | dppm | rank
d | Find a doublet with the central value at ppm0 and J as the coupling value based on the specified criterion. The optional parameter 'ratio' (1.4 as the default) specifies a limit for the ratio of peak intensities. The optional parameter 'dJ' (0.3 as the default) specifies a tolerance limit for the coupling value. | ppm0 | J | criterion,\<ratio\>,\<dJ\>
t | Find a triplet with the central value at ppm0 and J as the coupling value based on the specified criterion. The optional parameter 'ratio' (1.3 as the default) specifies a limit for the ratio of the intensities of the two side peaks. The optional parameter 'dJ' (0.35 as the default) specifies a tolerance limit for the coupling value. | ppm0 | J | criterion,\<ratio\>,\<dJ\>
q | Find a quadruplet with the central value at ppm0 and J as the coupling value. The optional parameter 'ratio' (3 as the default) specifies a limit for the ratio of peak intensities. The optional parameter 'dJ' (0.3 as the default) specifies a tolerance limit for the coupling value. | ppm0 | J | criterion,\<ratio\>,\<dJ\>
m | Find a quintet with the central value at ppm0 and J as the coupling value. The optional parameter 'ratio' (1.1 as the default) specifies a limit for the ratio of peak intensities. The optional parameter 'dJ' (0.3 as the default) specifies a tolerance limit for the coupling value. | ppm0 | J | criterion,\<ratio\>,\<dJ\>
m2 | Find a septet with the central value at ppm0 and J as the coupling value. The optional parameter 'ratio' (1.1 as the default) specifies a limit for the ratio of peak intensities. The optional parameter 'dJ' (0.3 as the default) specifies a tolerance limit for the coupling value.  | ppm0 | J | criterion,\<ratio\>,\<dJ\>
dd | Find a doublet of doublet with the central value at ppm0 and J1,J2 as coupling values based on the specified criterion. The optional parameter 'ratio' (2.2 as the default) specifies the limit of the ratio of peak intensities. | ppm0 | J1,J2 | criterion,\<ratio\> 
Rule r1 | Among the peaks having a S/N greater than 'ratioPN' (25 as the default), take the nth peak (rank>0) in increasing ppm order, otherwise (rank<0) in decreasing ppm order | ppm1 | ppm2 | rank,\<ratioPN\>
Rule r2 | Among the peaks having a S/N greater than 'ratioPN' (25 as the default), take the first peak which is distant at least Jmin Hz but not more than Jmax Hz from the first peak of the selected ppm interval. If Jmin is positive, consider the first peak from the smallest ppm, otherwise from the largest ppm. Jmax will have automatically the same sign that Jmin | ppm1 | ppm2 | Jmin,Jmax,\<ratioPN\>
Rule r3 | Among doublets that have a ratio between intensities lower or equal to ratio, take one which has the greatest intensity | ppm0 | J | ratio 
Rule r4 | Find the doublet based on the ppm0 and J parameters , then also take the two peaks of greatest intensities located between the two peaks of the doublet | ppm0 | J | dJ
Rule r5 | Find the doublet according to the parameters ppm0 and J but with the central value ppm0 located in the interval [ppm1, ppm2]. Take the doublet with the highest intensity. The optional parameters 'criterion', 'ratio', and 'dJ' play the same roles as those described above.  | ppm0 | J | ppm1,ppm2,\<criterion\>,\<ratio\>,\<dJ\>
Rule r6 | Find a multiplet having N peaks (nbpeaks) separated by at most D Hz and at least 1 Hz. Peaks must be contiguous. | ppm1 | ppm2 | nbpeaks,D
Rule r7 | Take the highest intensity peak in the selected zone. Then if some peaks are close to the first one in intensity (ratio<2) and in distance (D Hz) then also take these peaks. | ppm1 | ppm2 | ratio,D
Rule r8 | find 'nbpeaks' consecutive peaks having a coupling value equal to 'J' in the ppm range (e.g shikimic acid). The optional parameter 'snrthres' specifies the peak-to-noise ratio (5 as the default) below which peaks are ignored.   | ppm1 | ppm2 | J,nbpeaks,\<snrthres\>

### 4.4. Identification criterion

For patterns `d`, `t`, `q`, `m`, `m2`, `dd` and rule `r5`, `criterion`
must be between `0` and `3`:

-   **`criterion=0`**: considers both the ppm difference and the
    coupling-value difference (default).
-   **`criterion=1`**: same as criterion 0, with the peak-intensity
    ratio difference also taken into account.
-   **`criterion=2`**: considers the coupling-value difference and the
    peak-intensity ratio difference.
-   **`criterion=3`**: considers only the ppm difference.

### 4.5. Tolerances for pattern matching

For most patterns and rules, additional tolerances can be specified in
`P3`. They are optional; default values are provided in the [Patterns /
Rules for Peak Assignments
documentation](https://github.com/djacob65/RnmrQuant1D/wiki/3%E2%80%90Quantification-profile#peak-quantification).

-   **`ratio`**: maximum allowed ratio between peak amplitudes
    (`max/min`).
-   **`dHz`**: maximum absolute difference allowed for the coupling
    value, in Hz. The pattern table above uses the parameter name `dJ`
    for the corresponding coupling tolerance.
-   **`dS`**: maximum allowed difference, expressed as a percentage,
    between the full widths at half maximum (FWHM) of two peaks.

<img width="947" height="495" alt="image" src="https://github.com/user-attachments/assets/c695822f-11b3-41a5-a794-794376e7cae0" />

The fitting and identification steps optimize a mathematical
representation of the spectrum; they do not, by themselves, establish
that the resulting peak decomposition is physically unique.
Consequently, wider tolerances may be useful when searching for a
pattern (e.g. `d`, `t` or `q`) in a region with substantial overlap. For
example, the values `ratio=10`, `dHz=0.6` and `dS=120` can be used to
make the initial search more permissive.

If a pattern is identified under these conditions, one of its peaks may
have been overestimated or underestimated. A **post-identification
adjustment** can then be applied, but only when `dS>65`. This adjustment
is available only for patterns `d`, `t` and `q`.

<img width="1242" height="531" alt="image" src="https://github.com/user-attachments/assets/e0f9e90f-4888-4fde-a581-ea3984e4cefb" />

The example shows the doublet of alpha-glucose, one of whose peaks
strongly overlaps another signal. The post-identification adjustment
corrects the peak amplitudes after the pattern has been identified.

<br>

## 5. The `quantif` section

The `quantif` section defines the compounds to be identified, integrated
and quantified. It can contain several lines; each line has **nine
columns**. A compound can be defined on several lines, and several
compounds can be associated with the same deconvolution zone.

![Example of the quantif
section](https://github.com/user-attachments/assets/b95a4fca-277f-4e76-99d0-29ec138c342d)

-   The first column must contain the keyword **`quantif`**.
-   The second column contains the compound name. This name must also
    appear in the `compound` section.
-   **`Pattern`**, **`P1`**, **`P2`** and **`P3`** define the method
    used to identify the compound in the region, as described in
    [Section 4.3](#43-patterns-and-rules-for-peak-assignment).
-   **`calibration`** allows the spectrum to be calibrated before
    applying the rule or searching for the pattern. Its format is the
    same as the calibration setting described in the `preprocess`
    section. A value of `0` means that no calibration is applied.
-   **`SNRMIN`** specifies the minimum signal-to-noise ratio required
    for the compound to be quantified.
-   **`NP`** defines the number of protons corresponding to the
    identified pattern.
-   **`CF`** applies a correction factor to the integral of the peaks
    included in the pattern.
-   **`zone`** must correspond to a deconvolution zone defined in the
    `fitting` section.

### 5.1. Calibration

Calibration is recommended whenever a suitable signal is available: a
singlet or doublet in the selected region that is not overlapped by
other peaks and has the greatest intensity within the calibration
interval.

Calibration helps constrain the other parameters and makes the
identification more robust. In particular, the ppm interval used by
pattern `b` is more reliable when chemical-shift variations have been
corrected.

When a calibration is specified for a quantification zone, the ppm
values in columns `P1`, `P2` and `P3` must refer to the **calibrated ppm
scale**.

<br>

## 6. The `compound` section

The `compound` section gives the molar mass (MW) of the target chemical
compounds. It contains one row per compound.

![Example of the compound
section](https://github.com/user-attachments/assets/4765913c-c72c-439c-baa5-b51152c27185)

-   The first column must contain the keyword **`compound`**.
-   The second column contains the compound name.
-   **`MW`** gives the molar mass.

<br>

## 7. Checking and refining a profile

Profile development should be iterative. Test the profile against
representative spectra and inspect the resulting peak models and
compound assignments. In particular, check that:

-   the preprocessing produces correctly phased and calibrated spectra;
-   the selected fitting regions are sufficiently narrow and their
    endpoints lie on the baseline;
-   filtering does not remove shoulders that are needed to distinguish
    overlapping peaks;
-   the baseline correction follows the observed baseline without
    removing real signals;
-   the peak models are plausible and do not rely on excessive asymmetry
    or unnecessarily permissive constraints;
-   the selected patterns or rules identify the intended signals
    consistently across the representative dataset;
-   the signals used for quantification have sufficient intensity and
    are not completely overlapped by unrelated resonances.

The [profile-check
documentation](https://github.com/djacob65/RnmrQuant1D/wiki/4%E2%80%90profile%E2%80%90check)
explains how to check a quantification profile by integrating the
patterns and visualizing them.

The [Complementary tool
documentation](https://github.com/djacob65/RnmrQuant1D/wiki/6%E2%80%90Complementary-tool)
describes how to use **NMRProcFlow** to find and verify suitable peak
models or rules for identifying a target compound.
