[SS1](https://1drv.ms/u/s!AliB3lTCgkilg4xo9aBBy5X3rjKWTA)
[ss](https://1drv.ms/u/s!AliB3lTCgkilg4xn421ylSs2nu0n_g)
-Changed the file name to KCPDCrimeData.csv(Quicker to write)
- Import csv
-Month from number function- passing "n" as a placeholder integer
    -Calendar dictionary with numbers as keys, and corresponding months as values.
    -Return the calendar at index[n] to output the month
-Read in file function-passing the data file through it
    -Set up an empty list for the data
    -open the file and use the encoding="utf-8"
    -read the csv and split it into rows, appending the list with the data
    -close the file
    -return the list
-Create reported data dict function-passing read_in_file
    -Call the read_in_file function
    -set the key_count to 0
    - for loop: for the key in the dataList, try the key and add one to the index value. Except a key error and set the key to 1 if there is an error
-Create offense dict function- pass dataList through
    -return create_offense_dict(dataList,"Offense")
-Create offense by zip function-passing dataList
    -Call read_in_file()
    -set offense_by_zip_dict to the create offense by zip function at(dataList)
-Create reported month dict
    -Month=create_reported_month_dict(dataList) and call it
-main function
    -While loop
       -user_file gets their input to determine their file
       -run the user_file through read_in_file and set that to dataList
       -if the list equals -1, output that the file is not found 
       -call the create_reported_month_dict() and print the month
       -maxx is the max of month, get method to find it
       -print the output for highest crime in thre month
       -repeat same for offenses and output the highest offense commmited 
if__name__=="__main__", call main
[Source code](https://github.com/Alifielder/CS101Lab/tree/main/Assignment9)