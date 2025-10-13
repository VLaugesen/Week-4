# Week-4
Repo for the week 4 SU assignment

## Description
This program is used to download a list of pdf files given in an input excel file. The main program can be found in *downloader.ipynb*. The provided excel files can be found in the *data* folder. 

## Dependencies
The required packages can be found in *requirements.txt* and can be installed with 
`pip install -r requirements.txt`

## Running the program
The first cell in the notebook species a few variables the program uses. These are:

- `index, first_url, second_url`: These specify the columns to use for indexing the pdf files, and the first and second url to try.
- `input_path`: Specifies the path to the input file.
- `output_path`: Specifies the path to save the pdf files to. Be default it creates a folder named "Output" in the working directory.

The program is run by calling the function `download_concurrent`