Thank you for using Optopsy!

This page gives an overview of all public Optopsy functions. 

All functions are exposed in optopsy.* namespace, please consult the sidebar to see API reference for all option strategies currently supported in Optopsy.

Optopsy does not fetch or maintain your dataset, you are free to use data from anywhere as you require. All of Optopsy's strategy functions expect a pandas DataFrame as the first parameter with the following columns and dtypes:

* underlying_symbol (_object_)
* underlying_price (_float64_)
* option_type (_object, str starting with "c" or "p" for "call"/"put" options_)
* expiration (_datetime64[ns]_)
* quote_date (_datetime64[ns]_)
* strike (_int64_ or _float64_)
* bid (_float64_)
* ask (_float64_)

If your dataset is already in a pandas DataFrame with the exact headings above, you should not need to do any extra work before calling Optopsy functions. However, if your dataset is from a CSV file and not setup as above, you can use Optopsy's provided convenience function `csv_data()` to help convert your CSV data. Please consult the API reference on how to use this function.
