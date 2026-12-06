# oasis45

Group-average cortical template from 45 subjects of OASIS-1 (Open Access
Series of Imaging Studies, cross-sectional release): the subjects of the MASI
Lab multi-atlas segmentation set (Huo et al., SLANT). This is the template MASI
production runs of BISCUIT use (`--reg oasis45`).

**License:** CC BY-NC 4.0 (see [LICENSE](LICENSE)).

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
- Marcus DS et al. Open Access Series of Imaging Studies (OASIS):
  cross-sectional MRI data in young, middle aged, nondemented, and demented
  older adults. *J Cogn Neurosci* 19:1498–1507 (2007).
  https://doi.org/10.1162/jocn.2007.19.9.1498

and include the OASIS acknowledgment in [LICENSE](LICENSE).
