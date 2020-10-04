## CSV Data
Optopsy currently supports importing data directly from CSV files.

`csv_data(file_path, underlying_symbol=0, underlying_price=1, option_type=2, expiration=3, quote_date=4, strike=5 bid=6, ask=7`

This is a convenience function to map your CSV file to the expected internal columns for Optopsy. 

**Parameters**
* **file_path** (_str, required_): A string representing the _relative_ filepath to search for the data file

The integer parameters (_underlying_symbol, underlying_price, option_type, expiration, quote_date, strike, bid, ask_) represent the column number of the CSV file to use for the option data point. It is 0-indexed, meaning '0' maps to the first column of your CSV file. 

Under the hood it uses pandas `read_csv` function to perform the import. If you encounter any issues using this function, it is advised to just use pandas import functions to manually create the formatted DataFrames.