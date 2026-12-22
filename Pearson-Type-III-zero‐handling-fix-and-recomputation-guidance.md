## Pinned note: Pearson Type III zero-handling fix and recomputation guidance

### What changed

A bug was identified in Pearson Type III distribution fitting for SPI/SPEI:

- **Issue:** [#1562 — Pearson Type III SPI double-counts zeros: zeros stay in the L-moment fit and are added again as the zero mass](https://github.com/monocongo/climate_indices/issues/1562)
- **Fix PR:** [#1563 — fix(compute): fit Pearson Type III to the non-zero component only](https://github.com/monocongo/climate_indices/pull/1563), which closes #1562

Previously, Pearson Type III SPI kept zero-precipitation values in the L-moment fit **and** also added them as a separate zero mass. This meant zeros were effectively counted twice.

The fix fits the continuous Pearson Type III component using **only the non-zero calibration values**, while still estimating the probability of zero from all non-missing values.

### Do I need to recompute my data?

**Yes, for affected Pearson Type III outputs — but this is not a blanket requirement for every dataset.**

You should recompute/refit if:

- You use **Pearson Type III SPI or SPEI**
- Your **calibration period contains exact zeros**
- You have saved fitted parameters such as `loc`, `scale`, `skew`, and `prob_zero`
- You derived products from those fitted parameters, e.g. gridded SPI/SPEI, drought classifications, etc.

The release-prep PR [#1679](https://github.com/monocongo/climate_indices/pull/1679) notes:

> Pearson Type III SPI no longer double-counts zeros in the L-moment fit. Refit saved parameters; outputs change for Pearson SPI when the calibration period contains zeros.

The 3.3.0 release notes also state that users with zero accumulations in the calibration period **must refit saved parameters**.

### What to recompute

- Refit saved Pearson Type III parameters:
  - `loc`
  - `scale`
  - `skew`
  - `prob_zero`
- Recompute Pearson Type III SPI/SPEI outputs using the refitted parameters
- Recompute any downstream products derived from those outputs

### What is not affected

- **Gamma-based SPI/SPEI** outputs are not affected by this Pearson Type III change
- Pearson Type III outputs whose calibration period has **no exact zeros** should be numerically unchanged
- If you have cached Pearson Type III parameters, **refit them rather than reusing old parameters**

### Checklist

- [ ] Confirm whether your dataset uses Pearson Type III SPI/SPEI
- [ ] Check whether the calibration period contains exact zeros
- [ ] Refit saved Pearson Type III parameters
- [ ] Recompute affected Pearson Type III outputs
- [ ] Recompute downstream products that depend on those outputs
- [ ] Do not reuse cached Pearson Type III parameters from affected calibration periods

### References

- Issue: [#1562](https://github.com/monocongo/climate_indices/issues/1562)
- Fix PR: [#1563](https://github.com/monocongo/climate_indices/pull/1563)
- Release-prep PR: [#1679](https://github.com/monocongo/climate_indices/pull/1679)
- Release notes: 3.3.0

**Summary:** Recompute affected Pearson Type III products and refit saved parameters when the calibration period contains zeros. Gamma-based products and Pearson Type III calibrations with no exact zeros are not expected to change.