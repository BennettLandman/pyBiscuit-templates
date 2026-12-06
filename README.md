# pyBiscuit templates

Cortical registration templates used by [BISCUIT](https://github.com/ilwoolyu)
and [pyBiscuit](https://github.com/BennettLandman/pyBiscuit) for spherical
harmonics–based surface registration (HSD).

Each template is a **group average**: per-vertex mean and variance of
mean curvature, sulcal depth and inflated-surface curvature after registration
of a cohort, plus the mean white and inflated surfaces, all on a shared
icosahedral mesh (ico7, 163,842 vertices; faces identical to
`sphere_327680.vtk`). No subject-level data are included.

The templates were created by Ilwoo Lyu while working in the MASI Lab
(Bennett Landman, Vanderbilt University). They are byte-identical to the copies
in `/opt/biscuit/reg/` of the BISCUIT 2.2 container (`biscuit_FC_v2.2.sif`);
`MANIFEST.sha256` lists every file's hash.

## Templates and licenses

Each folder has its own `LICENSE` and `README.md`. **The licenses differ**,
because each one is the most permissive license that its source data allow.

| Folder | Source cohort | License |
|---|---|---|
| [`reg/mb101`](reg/mb101) | Mindboggle-101 (101 subjects) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [`reg/oasis45`](reg/oasis45) | 45 OASIS-1 subjects (the MASI multi-atlas set) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) |
| [`reg/hcp1058`](reg/hcp1058) | Human Connectome Project, 1,058 subjects | [WU-Minn HCP Open Access Data Use Terms](https://www.humanconnectome.org/study/hcp-young-adult/document/wu-minn-hcp-consortium-open-access-data-use-terms) |

By downloading or using `reg/hcp1058` you agree to the HCP Open Access Data
Use Terms. If you need only one template, use only that folder; the folders
are independent.

## Use with pyBiscuit

```bash
git clone --depth 1 https://github.com/BennettLandman/pyBiscuit-templates.git
pybiscuit fetch-assets --from-dir pyBiscuit-templates
```

`fetch-assets` copies the files into the pyBiscuit asset cache and checks
each one against the SHA-256 registry shipped with pyBiscuit.

## Citation

Cite the BISCUIT/HSD paper and the source dataset of the template you use
(see each folder's README):

> Lyu I, Kang H, Woodward ND, Styner MA, Landman BA. Hierarchical spherical
> deformation for cortical surface registration. *Medical Image Analysis*
> 57:72–88 (2019). https://doi.org/10.1016/j.media.2019.06.013

## Make your own

To build a template from your own cohort, see the HSD scripts:
https://github.com/ilwoolyu/HSD/tree/master/script
