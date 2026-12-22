# Combining tables with pandas

When should you stack rows, place columns side by side or match records by index? This [Python walkthrough](build/pandas-datamunging.py) uses small DataFrames so you can see what each operation does to the result.

## Try the examples

Run the script one section at a time in an interactive Python session with pandas and NumPy. Display each result as you go.

| Operation | What to look for |
| --- | --- |
| `pd.concat` | The frames stack vertically by default. Check whether index labels repeat. |
| `pd.concat(..., axis=1)` | Columns sit side by side, aligned by index. |
| `df1.join(df2)` | The default left join retains the keys in `df1`. |
| `df1.join(df2, how="outer")` | Keys from both frames survive. Look for missing values where a key has no match. |

## Practice with Orion Star

The [data folder](data/) includes relational tables and the [business case](data/Orion_Star_Business_case.pptx). As an exercise, compare a pandas join with its SQL equivalent using [customers](data/CUSTOMER.csv) and [customer orders](data/CUSTOMER_ORDERS.csv). The walkthrough itself constructs its examples in memory.
