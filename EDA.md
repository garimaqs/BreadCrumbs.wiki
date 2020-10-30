# Pandas Profiling

## Install package directly from python script
```
!pip install pandas_profiling
```

## Import package
```
from pandas_profiling import ProfileReport
```
## Generating a report
```
report = ProfileReport(df)
report.to_file(output_file='output.html')
```