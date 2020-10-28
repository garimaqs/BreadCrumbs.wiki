# [csv](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)
## Basic: <br>
`df = pd.read_csv(r'path/to/csv/file.csv') `

## Options: <br>
 Option | Use-case | Example-syntax | 
---|---|---|
header = row_no | sets the 'row_no'th row values as column names in the dataframe | `pd.read_csv(r'path/to/csv/file.csv', header=0)` |
header = None | explicitly prevents reading-in column headers from the dataset| `pd.read_csv(r'path/to/csv/file.csv', header=None)`|
names = ['list', 'of', 'names'] | assign names to columns of the imported dataset |`pd.read_csv(r'path/to/csv/file.csv', names=['my_col_name1', 'my_col_name2', 'my_col_name3'])`|
usecols = ['list', 'of', 'columns', 'to', 'import'] | specifies which columns of the dataset are to be imported | `pd.read_csv(r'path/to/csv/file.csv', usecols=['wanted_col1', 'wanted_col2'])` | 


# excel
# dta
# txt
# pdf