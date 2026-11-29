**Topic:**

Corporate Innovation and Stock Returns

**Question:**

Do companies with more patents earn higher future stock returns?

**Data:**

WRDS US Patents (Wharton Research Data Services, 2026) lists every US patent with its grant date, its owner and the citations it receives. Its link table connects patents to the Compustat company identifier (gvkey). Compustat (S&P Global Market Intelligence, 2026) provides annual financial statements. CRSP (Center for Research in Security Prices, 2026) provides monthly stock returns, prices, share types and the final returns of stocks that stop trading (delisting returns). CRSP also provides the link table between the Compustat and CRSP company identifiers. For the risk adjustment in Section 7 we also download the Fama–French risk factors from WRDS (French, 2026). 

**Methods:**

1) We test whether US companies that receive more patents earn higher stock returns in the following year. 

2) We combine WRDS US Patents, Compustat and CRSP for 24,154 firm-years (one company in one year) from 2011 to 2019. Each year at the end of June, the date used by Hirshleifer, Hsu and Li (2013), we place firms that received no patents in the previous calendar year in one group. 

3) We split the other firms into three equal groups by patents per dollar of assets. 

4) We then compare their stock returns from July to the following June after subtracting the market return.

**Main results**

**Returns by patent group**

Average 12-month market-adjusted returns rise across the groups. They are -1.0% for firms without patents and 1.7%, 3.2% and 7.1% for the Low, Mid and High groups (Table 9). The gap between the High and None groups is 8.1 percentage points. Table 9 also gives the standard error of each mean. We obtain the means and their standard errors from a regression of the return on the four group indicators without a constant. The High-minus-None gap is statistically significant (p < 0.001).

The median return gives a smaller gap. The median High firm earns 2.4% against -1.8% for None firms. This is a gap of only 4.3 points. A few large winners raise the High mean above the median. This is why the High diamond (the mean) lies above the line inside its box (the median) in Figure 2. The figure also shows that the gaps between groups are small compared with the spread within each group. Half of all firm-years earn between -23.1% and 24.6%. Weighting firms by market value gives a gap of 8.9 points. With this weighting the Mid group earns 4.9% and the High group 7.7%. Compounding the monthly returns gives a gap of 5.5 points.

**The gap year by year**

The gap is positive in 8 of the 9 years (Figure 3). When each year counts as one observation the average equal-weighted gap is 7.8 points (p = 0.016). The value-weighted gap is positive in 8 of the 9 years and averages 6.9 points (p = 0.037). The two largest gaps come in 2018 and 2013 (20.4 and 17.5 points). The windows of 2018 and 2019 run from July 2019 to June 2021. They cover the COVID crash and the rebound that favoured small growth and technology stocks. The gaps in these two years are 20.4 and 9.4 points.

**Comparing similar firms**

Table 10 compares firms that are otherwise alike. With year effects only (column 1) the High coefficient is 7.9 points (p < 0.001). Adding the firm controls reduces it to 5.8 points (column 2). Adding industry effects reduces it further to 5.4 points (column 3, p = 0.002). About 33% of the raw gap reflects the type of firms in the High group. The rest remains after the controls. Column 3 uses 20,983 of the 24,154 firm-years because firm-years with a missing control drop out. The Low and Mid coefficients fall to 1.1 and 1.1 points. Neither is statistically significant at the 5% level.

Most controls have the expected signs. Firms with more R&D earn more. An increase of 10 percentage points in R&D relative to assets goes with a return that is 1.3 points higher (significant only at the 10% level). More profitable firms also earn more (1.6 points per 10 points of ROA). Firms with high accruals earn less, as Sloan (1996) found (2.3 points less per 10 points of accruals). Firms that report no R&D earn 2.5 points less. Momentum has a negative sign: stocks that rose most over the past year earned less in our windows. Column 4 measures innovation by the log number of patents instead of groups. More patents still go with higher returns (p < 0.001). Column 5 uses compounded returns. Its High gap is 3.0 points (p = 0.121), smaller than with summed returns and not statistically significant.

H1 holds in the raw data and after controls. The direction matches Hirshleifer, Hsu and Li (2013). Section 7 shows that the gap after controls depends partly on 2018 and 2019 and on how returns are measured.
