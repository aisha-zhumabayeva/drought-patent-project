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

Average 12-month market-adjusted returns rise across the groups. They are -1.0% for firms without patents and 1.7%, 3.2% and 7.1% for the Low, Mid and High groups. The gap between the High and None groups is 8.1 percentage points. 

The median return gives a smaller gap. The median High firm earns 2.4% against -1.8% for None firms. This is a gap of only 4.3 points. A few large winners raise the High mean above the median.

Half of all firm-years earn between -23.1% and 24.6%. Weighting firms by market value gives a gap of 8.9 points. With this weighting the Mid group earns 4.9% and the High group 7.7%. Compounding the monthly returns gives a gap of 5.5 points.

**The gap year by year**

The return gap measures a gap in  12-month returns of High-patent and no-patent firms by year. 
The return gap between High-patent and no-patent firms gap is positive in 8 of the 9 years. When each year counts as one observation the average equal-weighted gap is 7.8 points (p = 0.016). The value-weighted gap is positive in 8 of the 9 years and averages 6.9 points (p = 0.037). The two largest gaps come in 2018 and 2013 (20.4 and 17.5 points). The windows of 2018 and 2019 run from July 2019 to June 2021. They cover the COVID crash and the rebound that favoured small growth and technology stocks. The gaps in these two years are 20.4 and 9.4 points.
