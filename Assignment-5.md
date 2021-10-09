The Linda Hall library wants to come up with a new library card numbering system for students.  The card number’s first 5characters areA-Z, which will normally be the first five characters of the student's name.  The next character at index 5is a string value of either 1, 2, or 3 which represents the different schools; SCE, School of Law, or College of Arts and Sciences.  The character at index 6is either 1, 2, 3, or 4.  These are the grade levels; Freshman, Sophomore, Junior, and Senior. The next 2 characters are 0-9, and the last character at index 9 is the check digit to verify the previous values.  The last character is also 0-9.
![Screenshot 1(Source code part 1)](https://1drv.ms/u/s!AliB3lTCgkilg4xPac9Zu01HUU1UxQ?e=gMKoTK)
^For lines 1-57, 1-41 pictured above:
* For get_school, I passed lib_card(The user input of their library card) through. The function takes the index at 5 to determine if it meets the school assigned to that digit. If it doesn't match any, it returns that it is invalid
* For get_grade, I passed lib_card through and determined if index 6 matches the numeric grade assigned(1-4 for fresh-senior). If it is not any of the assigned values, the function calls the library card invalid.
* For get_check_digit, the library card value is passed through. The length of the string is used to adjust the sum, using the formula shown in class.
* For verify_check_dig, using an if statement, the length is determined to see if it meets the 10 digit requirement. A for loop is used to determine the characteristics of the card, producing false, and the according to error statement. The first 5 digits are letters, the next is the school digit, the 6th index is the grade, and the last 3 digits are random 0-9 numbers. If the lib_card input meets all of these requirements, the for loop outputs that the card is valid 
![Screenshot 2(Source Code part 2)](https://1drv.ms/u/s!AliB3lTCgkilg4xMMISMn2UK6ZTWtA?e=zXaflp)
^For lines 58-71, 40-71 pictured
* In the main() function, a while loop is set up to get the user input for lib_card. If the card is valid, the function will output that it is valid, the grade of the cardholder, and the school they belong to. Otherwise, it will output that the card is invalid.
* Called main so the program would run
![Screenshot 3(Output)](https://1drv.ms/u/s!AliB3lTCgkilg4xOkpi8bRfJNi_pGg?e=VjWpkZ)
*Tested with input"ABCDE12340"