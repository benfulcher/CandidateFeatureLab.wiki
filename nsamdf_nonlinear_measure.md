Quick adaptation of [`nsamdf_nonlinear_measure`](https://github.com/benfulcher/nonlinearity_measure) into two features:

```matlab
nsamdf_nonlinear_measure(x,1,14,0.5,1,7,false)     nsamdf_1_14_05_1_7
nsamdf_nonlinear_measure(x_z,1,14,0.5,1,7,false)     nsamdf_z_1_14_05_1_7
```

The second takes _z_-scored time series as inputs; both use the output `L`:

```matlab
nsamdf_1_14_05_1_7.L      nsamdf_1_14_05_1_7_L       nonlinear
nsamdf_z_1_14_05_1_7.L    nsamdf_z_1_14_05_1_7_L     nonlinear
```

### Raw: `nsamdf_1_14_05_1_7_L`

The first feature, `nsamdf_1_14_05_1_7_L`, is strongly biased by spread-related measures.
E.g., with `standard_deviation` (log scale):

![](img/nsamdf_std.png)

There are a family of similar ones:

![](img/nsamdf_raw_pairwise.png)

### _z_-Scored: `nsamdf_z_1_14_05_1_7_L`

```matlab
TS_SimSearch(7704,'tsOrOps','ops','numNeighbors',30,'whatData','HCTSA_merged.mat','whatPlots',{'scatter','matrix'})
```

This one is very similar to a range of features:

![](img/nsamdf_z_scatters.png)

A couple of simple to interpret ones:

```matlab
TS_FeatureFeatureScatter(loadedData,[871,7704],false)
TS_FeatureFeatureScatter(loadedData,[88,7704],false)
```

The euclidean distance of stretched-out line segments of the time series:

![](img/nsamdf_z_CID.png)

The proportion of zero-crossings:
![](img/nsamdf_z_zcross.png)
