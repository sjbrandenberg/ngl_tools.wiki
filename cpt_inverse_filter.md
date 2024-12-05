# cpt_inverse_filter(qt, depth, **kwargs)

This function implements the thin-layer correction algorithm by Boulanger and DeJong (2018) to inverse-filter cone penetration test data to account for the effects of layering on measured CPT resistance.

## Citation  
Boulanger, R.W. and DeJong, J.T. (2018). 'Inverse filtering procedure to correct cone penetration data for thin-layer and transition effects.' 
  Cone Penetration Testing 2018 - Hicks, Pisano & Peuchen (Eds). 2018 Delft University of Technology, The Netherlands, ISBN 978-1-138-58449-5.

## Parameters
| argument | format | description |
| -------- | ------ | ----------- |
| **qt**   | Numpy array, dtype = float | cone tip resistance |
| **depth**    | Numpy array, dtype = float | depth to cpt measurement point |
| **<fs\>**   | Numpy array, dtype = float | cone sleeve friction |
| **<sigmav\>** | Numpy array, dtype = float | vertical total stress |
| **<sigmavp\>** | Numpy array, dtype = float | vertical effective stress |
| **<z50ref\>** | float | dimensionless depth filter parameter. default = 4.2 |
| **<m50\>** | float | filter exponent parameter. default = 0.5 |
| **<mq\>** | float | filter parameter for computing z50. default = 2.0 |
| **<mz\>** | float | filter parameter for computing w2. default = 3.0 |
| **<dc\>** | float | cone diameter in same units as depth. default = 0.03568 m |
| **<niter\>** | int | maximum number of iterations |
| **<remove_interface\>** | bool | whether to apply layer interface correction. default = True |
| **<rate_lim\>** | float | rate change in qt for defining an interface. default = 0.1. only applies when remove_interface = True |
| **<smooth\>** | bool | whether to apply a smoothing window to inverted data. default = True |
| **<tol\>** | float | convergence tolerance. default = 1.0e-6 |
| **<low_pass\>** | bool | whether to apply low pass filter after convergence. default = true |
| **<pa\>** | float | atmospheric pressure in same units as qt, fs, sigmav, and sigmavp. default = 101.325 kPa |

> [!NOTE]
> Variables enclosed in <> are optional keyword arguments.  If **fs** is provided, then **sigmav** and **sigmavp** must also be provided.
  
## Returns

| variable | format | description |
| -------- | ------ | ----------- |
| **qt_inv**   | Numpy array, dtype = float | inverse-filtered cone tip resistance |
| **<fs_inv\>** | Numpy array, dtype = float | inverse-filtered cone sleeve friction |
| **<Ic_inv\>** | Numpy array, dtype = float | inverse-filtered soil behavior type index |

> [!NOTE]
> **fs_inv** and **Ic_inv** are returned only if **fs**, **sigmav**, and **sigmavp** are specified.

> [!NOTE]
> cpt_inverse_filter calls the helper functions provide below.

## convolve(qt, zprime, C1, C2, z50ref, m50, mq, mz)

This function performs the convolution operation between the CPT tip resistance and the filter.  

### Parameters
  
| argument | format | description |
| -------- | ------ | ----------- |
| qt       | Numpy array, dtype = float | cone tip resistance |
| zprime   | Numpy array, dtype = float | dimensionless depth between a given depth and the cone tip. zprime = (depth - depth_tip) / dc |
| C1       | Numpy array, dtype = float | parameter used to define the w1 filter |
| C2       | Numpy array, dtype = float | parameter that is 0.8 for points above the cone tip, and 1.0 for points below the cone tip |
| z50ref   | float | dimensionless depth filter parameter |
| m50      | float | filter exponent parameter |
| mq       | float | filter parameter for computing z50 |
| mz       | float | filter parameter for computing w2 |

### Returns

| variable | format | description |
| -------- | ------ | ----------- |
| qt_convolved | Numpy array, dtype = float | convolved cone tip resistance |
  

## remove_interface_function(qtrial, depth, rate_lim, dc)

This function identifies layer interfaces and transition zones and sharpens the cone profile following
  the procedure described by Boulanger and DeJong (2018).
  
### Parameters

| argument | format | description |
| -------- | ------ | ----------- |
| qtrial   | Numpy array, dtype = float | trial values of cone tip resistance obtained by convolution |
| depth    | Numpy array, dtype = float | depth values |
| rate_lim | float | limiting rate of change of the log of cone tip resistance for identifying a transition zone |
| dc       | float | cone diameter in same units as depth |

### Returns   

| variable | format | description |
| -------- | ------ | ----------- |
| q_corrected | Numpy array, dtype = float | cone penetration test values after sharpening |

## smooth_function(y, span)
A function to smooth the cone data.

### Parameters

| argument | format | description |
| -------- | ------ | ----------- |
| y        | Numpy array, dtype = float | values to smooth |
| span     | int | number of data points to include in smoothing window |

### Returns 

| variable | format | description |
| -------- | ------ | ----------- |
| smooth_y | Numpy array, dtype = float | smoothed values |

## Example
```python
# Replicate Figure 5 from Boulanger and DeJong (2018)
import numpy as np
import matplotlib.pyplot as plt
import smt

q_t = []
zd_vec = []
N = 300
z50ref = 4.2
m50 = 0.5
mq = 2.0
mz = 3.0
dc = 0.03568
n_iter = 500
rate_lim = 0.1
tol = 1.e-6
dz_dec = 0.02/0.03568*dc

depth = np.linspace(0,210,N) * dc
zprime = (depth[:, np.newaxis] - depth) / dc

qt_a = np.full(N, 1.0)
qt_b = np.full(N, 10.0)
qt_c = np.full(N, 50.0)

layer1 = (depth>20*dc) & (depth<25*dc)
layer2 = (depth>50*dc) & (depth<60*dc)
layer3 = (depth>90*dc) & (depth<110*dc)
layer4 = (depth>140*dc) & (depth<200*dc)
qt_a[layer1] = 100
qt_a[layer2] = 100
qt_a[layer3] = 100
qt_a[layer4] = 100

qt_b[layer1] = 100
qt_b[layer2] = 100
qt_b[layer3] = 100
qt_b[layer4] = 100

qt_c[layer1] = 100
qt_c[layer2] = 100
qt_c[layer3] = 100
qt_c[layer4] = 100

C1 = 1.0 + zprime / 8.0
C1[zprime > 0] = 1.0
C1[zprime < -4.0] = 0.5
C2 = np.ones((len(zprime), len(zprime)), dtype=float)
C2[zprime < 0] = 0.8

# First convolve to get a layer-influenced profile
qt_a_convolved = smt.convolve(qt_a, zprime, C1, C2, z50ref, m50, mq, mz)
qt_b_convolved = smt.convolve(qt_b, zprime, C1, C2, z50ref, m50, mq, mz)
qt_c_convolved = smt.convolve(qt_c, zprime, C1, C2, z50ref, m50, mq, mz)

# Now apply inverse filter to recover original tip resistance
qt_a_inv_vec = smt.cpt_inverse_filter(qt_a_convolved, depth, low_pass=True, smooth=True, remove_interface=True)
qt_b_inv_vec = smt.cpt_inverse_filter(qt_b_convolved, depth, low_pass=True, smooth=True, remove_interface=True)
qt_c_inv_vec = smt.cpt_inverse_filter(qt_c_convolved, depth, low_pass=True, smooth=True, remove_interface=True, niter=500)


fig, ax = plt.subplots(ncols=3, sharey='row', sharex='row')
ax[0].plot(qt_a,depth/dc, c='black')
ax[0].plot(qt_a_convolved,depth/dc, c='red', linestyle='-.', linewidth=0.7)
ax[0].plot(qt_a_inv_vec,depth/dc, c='blue', linewidth=0.7)
ax[1].plot(qt_b,depth/dc, c='black')
ax[1].plot(qt_b_convolved,depth/dc, c='red', linestyle='-.', linewidth=0.7)
ax[1].plot(qt_b_inv_vec,depth/dc, c='blue', linewidth=0.7)
ax[2].plot(qt_c,depth/dc, c='black')
ax[2].plot(qt_c_convolved,depth/dc, c='red', linestyle='-.', linewidth=0.7)
ax[2].plot(qt_c_inv_vec,depth/dc, c='blue', linewidth=0.7)
ax[0].set_ylabel(r'$\frac{depth}{d_c}$')
ax[0].set_xlabel(r'$q_t$')
ax[1].set_xlabel(r'$q_t$')
ax[2].set_xlabel(r'$q_t$')
ax[0].invert_yaxis()
```

[[https://github.com/sjbrandenberg/ngl_tools/blob/main/images/cpt_inverse_filter.png|alt=plot of inverse-filtered data]]