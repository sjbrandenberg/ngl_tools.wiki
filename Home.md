# smt

The NGL Supported Modeling Team (SMT) members are Kristin J. Ulmer, Kenneth L. Hudson, Scott J. Brandenberg, Paolo Zimmaro, Steven L. Kramer, and Jonathan P. Stewart. We developed tools that process cone penetration test data, including inverse-filtering to remove thin layer effects following Boulanger and DeJong (2018), an agglomerative clustering algorithm by Hudson et al. (2024) to identify stratigraphic layers from inverse-filtered cone data, and a number of additional helper functions to compute soil behavior type index, overburden- and fines-corrected cone tip resistance, etc. 

The Python code developed by the supported modeling team contains the following functions primary functions. These functions use helper functions documented on the corresponding wiki pages.
 
| function       | description |
| -------------- | ----------- |
| [```cpt_inverse_filter(qt, depth, **kwargs)```](cpt_inverse_filter) | Apply Boulanger and DeJong (2018) inverse filter to correct for thin layer effects  |
| [```cpt_layering(qc1Ncs, Ic, depth, **kwargs)```](cpt_layering) | Apply Hudson et al. (2023) clustering algorithm to identify layers in CPT profile |
| [```get_pfs(Ic)```](smt_model) | Computes probability factor for liquefaction susceptibility. Ulmer et al. (2024)  |  
| [```get_pfts(csrm_hat, crr_hat)```](smt_model) | Computes probability factor for liquefaction triggering conditional on susceptibility. Ulmer et al. (2024) |
| [```get_pfmt(ztop, Ic)```](smt_model) | Computes probability factor for manifestation of a layer conditional on triggering of the layer. Ulmer et al. (2024)  |
| [```get_pmp(pfmt, pfts, pfs, Ksat, t)```](smt_model) | Computes probability of manifestation at surface of profile. Ulmer et al. (2024)  |



