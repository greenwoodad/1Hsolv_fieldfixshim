# 1Hsolv_fieldfixshim

A TopSpin AU program to adjust the magnetic field and shim using the proton signal of non-deuterated (protiated) NMR solvents.

`1Hsolv_fieldfixshim` identifies a suitable solvent proton signal, uses it to shim the sample, adjusts the magnetic field to place the signal at its specified reference position, and performs a final shim and field adjustment.

The program is intended for use with automated NMR experiments on samples prepared in protiated solvents. It can be configured as the shim program in ICON-NMR, with the lock program set to `LOCK-OFF`.

## Prerequisites and compatibility

The program has been tested with TopSpin 2, 3, and 4.

Two compatibility flags near the beginning of the source determine which TopSpin library functions and interfaces are used:

```c
#define READPEAKSDEFINED 1
#define BSMSDOUBLEDEFINED 1
```

These flags are independent and may need to be set to 0 if using Topspin 2.

### `READPEAKSDEFINED`

Controls how the program reads the processed peak list:

- `1`: Use the `readPeakList()` API.
- `0`: Use the older text-file method (`convertpeaklist txt`).

To check whether the API is available, look for `readPeakList` in:

```text
<TSHOME>/prog/include/lib/aulibp.h
```

On Linux, for example:

```sh
grep readPeakList <TSHOME>/prog/include/lib/aulibp.h
```

If the function is not available, set `READPEAKSDEFINED` to `0`; otherwise use `1`.

### `BSMSDOUBLEDEFINED`

Controls which interface is used to access the BSMS field setting:

- `1`: Use `GetBsmsDoubleValue()` and `PutBsmsFloatValue()`.
- `0`: Use the older BSMS interface, including `<inc/bsms_program>`.

The known settings for the tested systems are:

| TopSpin version | `BSMSDOUBLEDEFINED` |
|---|---:|
| TopSpin 2 | `0` |
| TopSpin 3 | `1` |
| TopSpin 4 | `1` |

The two flags should not be assumed to have the same value. In particular, determine `READPEAKSDEFINED` separately by checking for `readPeakList()` in the installed libraries.

If compilation fails, check the relevant flag and try the alternative setting.

## Installing

Place the AU source file in:

```text
<TSHOME>/exp/stan/nmr/au/src/user
```

Compile the AU program using the normal TopSpin AU compilation procedure.

## Configuration

### Solvent table

The solvent definitions are near the beginning of the source, in the `solvents[]` table.

The program reads the solvent name from the current dataset's `SOLVENT` parameter and looks for a matching entry. The solvent name must therefore match an entry in TopSpin's solvent table exactly.

Open `edsolv` and add any of the following solvents that you wish to use, if they are not already present:

- Acetic-H4
- Acetone-H6
- C6H6
- CH2Cl2
- CH3CN
- CHCl3
- Dioxane-H8
- DMF-H7
- DMSO-H6
- Ethanol-H6
- H2O
- Isopropanol-H8
- Methanol-H4
- Pyr-H5
- TFE-H3
- THF-H8
- Tol-H8

You may add other solvents as needed. It can be convenient to copy and edit the corresponding deuterated-solvent entries, although their boiling and freezing points will only be approximate.

For each protiated solvent, uncheck **Lock solvent** in `edsolv`.

### Field calibration (`fieldbyHz`)

The parameter `fieldbyHz` specifies the relationship between a frequency error in Hz and the corresponding BSMS field adjustment. It must be calibrated for each spectrometer.

The theoretical value based on the deuterium/proton frequency ratio is approximately 0.1535, but the actual value should be determined empirically. The current value in the source is:

```c
double fieldbyHz = 0.141;
```

To determine the appropriate value:

1. Insert a sample that produces a tall, sharp proton signal.
2. Tune, match, and shim the sample.
3. Turn off the lock and lock sweep.
4. Open the BSMS display (`bsmsdisp`) and navigate to the lock panel.
5. Collect a series of proton spectra at several different field settings.
6. Record the peak position in Hz at each field setting.
7. Perform a linear regression of field setting against peak position in Hz.

The slope gives the required `fieldbyHz` value, in field units/Hz. It should be in the neighborhood of 0.14, but use the measured value for the particular spectrometer.

Replace the value in the source and recompile the AU program.

### Adding additional solvents

To add a solvent, add one entry to the `solvents[]` table. Each entry has the following format:

```c
{"SolventName", numpeaks, highorlow, multiplicity, reference}
```

For example:

```c
{"NewSolvent", 1, 1, 1, 2.50},
```

The fields are:

**`SolventName`**

The exact solvent name as it appears in TopSpin's `SOLVENT` parameter.

**`numpeaks`**

The number of tall solvent multiplets to consider when selecting the signal. The value must be between 1 and 4.

For a solvent with one clearly identifiable signal, use `1`. For solvents with multiple signals that may be candidates depending on the relative peak heights, use a larger value.

**`highorlow`**

Determines which candidate signal is selected:

- `0`: Use the tallest candidate, without using selwid in TopShim.
- `1`: Use the tallest candidate, using selwid in Topshim.
- `2`: Select the most downfield candidate (highest chemical shift) among the specified number of tall multiplets.
- `3`: Select the most upfield candidate (lowest chemical shift) among the specified number of tall multiplets.

For `highorlow` values of 2 or 3, `numpeaks` determines how many of the tallest multiplets are considered before selecting by chemical shift.

For the ordinary single-signal case, use `numpeaks = 1` and choose 0 or 1 depending on whether selwid is desired.

**`multiplicity`**

Determines how the selected signal's component peaks are used to calculate its position:

- `1`: Use the tallest component peak.
- `2`: Average the positions of the two tallest component peaks.
- `3`: Average the positions of the four tallest component peaks.

For example, use `2` for a doublet or quartet when the desired reference is the center of the signal.

**`reference`**

The chemical shift, in ppm, to which the selected signal should be set.

The appropriate value may not be readily available for a neat protiated solvent. Solvent shifts measured in dilute solution, for example in CDCl3, are not necessarily appropriate for the neat solvent. If necessary, collect a spectrum of TMS in the solvent to determine a suitable reference value.

The reference values currently in the supplied table are approximate; isotope effects can cause appreciable differences from commonly quoted solvent shifts. They should be checked before being treated as accurate reference values.

## Spectrum quality and peak picking

The program performs an initial spectrum-quality check before attempting solvent peak identification.

### SNR check

The initial spectrum must have an SNR of at least 500. The value is determined using TopSpin's `SINO` command.

The program searches for a suitable 1.5 ppm noise region, avoiding the outer 1 ppm at each edge of the spectrum and preferring regions with fewer picked peaks and lower measured noise. It first scans relatively coarsely and then refines the selected region.

The spectrum must be at least 3.5 ppm wide for this check to be performed. If it is narrower, or if a valid SNR cannot be determined, field correction is aborted.

The minimum SNR and noise-region settings are defined near the beginning of the source:

```c
#define MINIMUM_SNR 500.0
#define NOISE_REGION_WIDTH 1.5
#define NOISE_EDGE_GUARD 1.0
```

The SNR check is performed once, on the initial full-spectrum acquisition. It is not repeated during subsequent solvent peak searches.

### Peak-list size

The program uses peak picking to identify solvent signals. To avoid exceeding its fixed 500-peak storage limit, it will increase the TopSpin `MI` peak-picking threshold and retry if too many peaks are returned.

The original `MI` setting is restored after peak picking. The number of retries is bounded; if the peak list still exceeds the limit, field correction is aborted.

The relevant settings are:

```c
#define MI_MAX_RETRIES 4
#define MI_RETRY_FLOOR 0.1
```

The program also filters weak peaks when grouping individual peaks into multiplets.

## Usage

### Running manually

1. Insert the sample.
2. Turn off the lock sweep.
3. Set the correct protiated solvent in TopSpin.
4. Tune and match the probe.
5. Run `1Hsolv_fieldfixshim` from the TopSpin command line.

The program will collect a proton spectrum, identify the appropriate solvent signal, perform the shim and field adjustments, and collect a final spectrum.

It uses a temporary experiment with experiment number `900 + expno`, where `expno` is the experiment number active when the program was started. For example, running it from experiment 1 uses experiment 901.

The program restores the original dataset and its relevant display and processing settings when it finishes.

### Using with ICON-NMR

In the ICON-NMR configuration, edit the solvent-specific locking and shimming programs.

For each protiated solvent:

- Set the lock program to `LOCK-OFF`.
- Set the shim program to `1Hsolv_fieldfixshim`.

Make sure the solvent name used by ICON-NMR matches an entry in the macro's solvent table and in TopSpin's solvent table.

## Error handling and return status

The program aborts field correction if it cannot identify a suitable solvent signal, if the initial spectrum fails the SNR check, or if peak picking or spectrum processing fails.

If the final TopShim operation reports an error, the program reports the failure but continues with the final spectrum collection and field adjustment. It returns `-1` to indicate that the final shim operation failed. A successful run returns `0`.

## Contributing

Pull requests are welcome.

## Author

**Alex Greenwood** — [Greenwoodad](https://github.com/Greenwoodad)

## License

MIT
