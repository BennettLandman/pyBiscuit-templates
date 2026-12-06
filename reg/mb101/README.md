# mb101

Group-average cortical template from the 101 subjects of Mindboggle-101. This
is the default template of the BISCUIT 2.2 container.

**License:** CC BY 4.0 (see [LICENSE](LICENSE)).

## Files

For each hemisphere (`lh`, `rh`), on the ico7 mesh (163,842 vertices):

| File | Content |
|---|---|
| `?h.curv.mean.txt`, `?h.curv.var.txt` | mean and variance of mean curvature |
| `?h.sulc.mean.txt`, `?h.sulc.var.txt` | mean and variance of sulcal depth |
| `?h.iH.mean.txt`, `?h.iH.var.txt` | mean and variance of the (sign-inverted) mean curvature of the inflated surface |
| `?h.white.vtk`, `?h.inflated.vtk` | mean white and inflated surfaces |

## Cite

- Lyu I et al. Hierarchical spherical deformation for cortical surface
  registration. *Med Image Anal* 57:72–88 (2019).
  https://doi.org/10.1016/j.media.2019.06.013
- Klein A, Tourville J. 101 labeled brain images and a consistent human
  cortical labeling protocol. *Front Neurosci* 6:171 (2012).
  https://doi.org/10.3389/fnins.2012.00171
