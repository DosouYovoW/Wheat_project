Compositional Spectral Balances for Random Forest Prediction of Spring Wheat Yield in Commercial Fields Using Sentinel-2 Imagery. 

Wilfried Dossou-Yovo1, Balwinder Kumar1, Haben Asgedom, Haider Habbas1 

1 Lakeland College, Vermilion, Alberta, Canada.       
2 Agriculture and Agri-Food Canada (AAFC), Saskatoon, Saskatchewan, Canada.        

**Highlights**

    Eight ILR balances represent relative reflectance across nine Sentinel-2 bands.     

    Strong correlations were less widespread among ILR balances than among indices.        

    ILR models reduced 2024 yield prediction errors in three of four approaches.       

    The best ILR model had 23.5% lower 2024 RMSE than the best vegetation-index model.        

**Abstract** 

This study compared conventional vegetation indices (VI) with compositional isometric log-ratio (ILR) spectral balances for random forest (RF) prediction of spring wheat yield, examining predictor redundancy and prediction performance. Yield-monitor and Sentinel-2 data were obtained from commercial fields across six growing seasons (2019–2024) in Alberta, Canada. Eight ILR balances were constructed from nine spectral bands using sequential binary partitioning. Predictor structure was examined using correlation analysis and principal component analysis (PCA). Four preprocessing approaches were compared: original predictors, PCA, correlation filtering, and correlation filtering followed by PCA. Models developed using 2019–2023 observations were evaluated on an internal test set and a held-out 2024 dataset. Accumulated local effects (ALE) were used to examine model responses. Vegetation indices exhibited extensive correlations, while ILR variation was distributed more broadly across principal components. Across all four approaches, ILR models achieved higher internal-test R2 (0.91–0.93) and lower RMSE (6.13–6.72 bu ac-1) than vegetation-index models (R2 = 0.82–0.91; RMSE = 6.78–9.69 bu ac-1). In 2024, ILR achieved lower RMSE and MAE under three approaches. Correlation filtering followed by PCA produced the lowest ILR validation RMSE (5.51 bu ac-1), 23.5% lower than the lowest vegetation-index RMSE (7.20 bu ac-1), obtained using original predictors. ALE showed nonlinear responses to vegetation indices and spectral balances. ILR balances offer a complementary representation for spring wheat yield prediction, with their validation advantage depending on preprocessing. Further evaluation across independent fields and seasons is needed.         

**Keywords:** compositional data analysis; isometric log-ratio; Sentinel-2; spring wheat; random forest; yield prediction 



<img width="4800" height="3000" alt="ILR_ELA_plot_line" src="https://github.com/user-attachments/assets/d96b3e9e-a2d6-45ee-9ac4-32e765ef11ce" />

 **Figure 1**: Accumulated local effects (ALE) of eight ILR spectral balances on spring wheat yield predicted by the baseline random forest model.

 
 <img width="6000" height="3000" alt="corr_plot" src="https://github.com/user-attachments/assets/98fe58d6-14d9-4199-a9cd-785eca8c4085" />
   
**Figure 2**: Pairwise correlation structure of (A) conventional vegetation indices and (B) isometric log-ratio (ILR) spectral balances derived from Sentinel-2 imagery. Values represent Pearson correlation coefficients.


