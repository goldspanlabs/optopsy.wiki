Thank you for using Optopsy!

This page gives an overview of all public Optopsy functions. 

All functions are exposed in optopsy.* namespace, please consult the sidebar to see API reference for all option strategies currently supported in Optopsy.

All of Optopsy's strategy functions expect a pandas DataFrame as the first parameter with the following columns:

* underlying_symbol
* underlying_price
* option_type
* expiration
* quote_date
* strike
* bid
* ask

If your dataset is already in a pandas DataFrame with the exact headings above, you should not need to do any extra work before calling Optopsy functions. However, if your dataset is from a CSV file and not setup as above, you can use Optopsy's provided convenience function `csv_data()` to help convert your CSV data. Please consult the API reference on how to use this function.
