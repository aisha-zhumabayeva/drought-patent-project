**Topic**

Corporate Innovation and Stock Returns

**Question**

Do companies with more patents earn higher future stock returns?

**Data**

WRDS US Patents (Wharton Research Data Services, 2026) lists every US patent with its grant date, its owner and the citations it receives. Its link table connects patents to the Compustat company identifier (gvkey). Compustat (S&P Global Market Intelligence, 2026) provides annual financial statements. CRSP (Center for Research in Security Prices, 2026) provides monthly stock returns, prices, share types and the final returns of stocks that stop trading (delisting returns). CRSP also provides the link table between the Compustat and CRSP company identifiers. For the risk adjustment we also download the Fama–French risk factors from WRDS (French, 2026). 

**Methods**

1) We test whether US companies that receive more patents earn higher stock returns in the following year. We also test whether the stock market misprices innovation.

2) We combine WRDS US Patents, Compustat and CRSP for 24,154 firm-years (one company in one year) from 2011 to 2019. Each year at the end of June, the date used by Hirshleifer, Hsu and Li (2013), we place firms that received no patents in the previous calendar year in one group. 

3) We split the other firms into three equal groups by patents per dollar of assets. 

4) We then compare their stock returns from July to the following June after subtracting the market return.

**Main results**

Firms in the top group beat firms without patents by 8.1 percentage points a year when we add up the monthly returns. 
When we compare firms of similar size, book-to-market ratio, research and development (R&D) spending and profitability the gap is still 5.4 points (p = 0.002). 
A p-value below 0.05 means that a gap of this size would be unlikely if the true gap were zero. 
Firms in the same year share market conditions, so we also run this comparison separately for each year and treat each year as one observation. 
The gap then averages 4.7 points and is not statistically significant (p = 0.152). 
When we compound the monthly returns the gap between similar firms is 3.0 points (not statistically significant). 
After adjusting for risk the monthly return of the top group over firms without patents is 0.50% when every stock counts equally (p = 0.006). 

**References**

Wharton Research Data Services (2026) WRDS US Patents. Accessed November 2026.
