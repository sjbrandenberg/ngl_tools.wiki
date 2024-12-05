Welcome to the ngl_tools wiki!

# smt

The supported modeling team developed a Python code that contains the following functions.
 
| function       | description |
| -------------- | ----------- |
| [```cpt_inverse_filter(qt, depth, **kwargs)```](cpt_inverse_filter) | Apply Boulanger and DeJong (2018) inverse filter to correct for thin layer effects  |
| [```cpt_layering(qc1Ncs, Ic, depth, **kwargs)```](cpt_layering) | Apply Hudson et al. (2024) clustering algorithm to identify layers in CPT profile |
| [```get_pfs(Ic)```](smt_model) | Computes probability factor for liquefaction susceptibility |  
| [```get_pfts(csrm_hat, crr_hat)```](smt_model) | Computes probability factor for liquefaction triggering conditional on susceptibility |
| [```get_pfmt(ztop, Ic)```](smt_model) | Computes probability factor for manifestation of a layer conditional on triggering of the layer |
| [```get_pmp(pfmt, pfts, pfs, Ksat, t)```](smt_model) | Computes probability of manifestation at surface of profile |



