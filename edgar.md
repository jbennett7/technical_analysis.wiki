[edgar library in CRAN](https://cran.r-project.org/web/packages/edgar/index.html)

To get the list of companies that filed reports today:
```
library(edgar)

current_date <- as.Date(Sys.Date())
dmaster <- getDailyMaster(current_date)
head(dmaster)
```
```
      cik             company.name form.type date.filed
1 1000045   NICHOLAS FINANCIAL INC       8-K   20210308
2 1000209 MEDALLION FINANCIAL CORP         4   20210308
3 1000209 MEDALLION FINANCIAL CORP         4   20210308
4 1000209 MEDALLION FINANCIAL CORP         4   20210308
5 1000209 MEDALLION FINANCIAL CORP         4   20210308
6 1000209 MEDALLION FINANCIAL CORP         4   20210308
```
This also creates an Rda file: `Daily Indexes/daily_idx_20210308.Rda`. The contents of the `Rda` file:
```
load('Daily Indexes/daily_idx_20210308.Rda')
head(final.data)
```
```
      cik             company.name form.type date.filed
1 1000045   NICHOLAS FINANCIAL INC       8-K   20210308
2 1000209 MEDALLION FINANCIAL CORP         4   20210308
3 1000209 MEDALLION FINANCIAL CORP         4   20210308
4 1000209 MEDALLION FINANCIAL CORP         4   20210308
5 1000209 MEDALLION FINANCIAL CORP         4   20210308
6 1000209 MEDALLION FINANCIAL CORP         4   20210308
```

Some typical warning messages:
```
> getDailyMaster(as.Date(Sys.Date()))
 Daily master index is not availbale for this date.NULL
Warning message:
In dir.create("Daily Indexes") : 'Daily Indexes' already exists
```


The list of companies will be long. The list for yesterday has 2,880 unique filers (companies). We should filter by relevant `form.type`

To generate a list of companies that have filed a form 8-K today:

```
library(edgar)
current_date <- as.Date(Sys.Date())
dmaster <- getDailyMaster(current_date)
form8k_filers <- dmaster[dmaster$form.type == '8-K', ]
```