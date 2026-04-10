Specification
The software is to be developed to enable a call centre to be able to provide a quote for motor
insurance over the telephone and then send a printed quote out to a customer if required.
The screen layout is shown below:
The input fields for Date of Birth, Year first registered, Valuation, Estimated annual mileage and
Claim in last 5 years are validated. The Registration number field must not be blank.
The File menu has the menu options Open, Close, Print Quote and Exit.
The file is saved as a .txt file and is opened as Append so that if the file does not exist it will be
created otherwise records will be added at the end of the existing file. All the fields for a record are
separated by a comma and the last field in the record is saved with a newline character. The Engine
cc field is saved with the class letter only ie A, B, C, D or E. The file is to be used as an import file to a
spreadsheet application.
The Save Quote button prompts to ask the user if they want to print the quote. If the response is Yes
the quote is printed and then the quote record is saved to the file otherwise the quote is not printed
and the quote record is saved to the file. All the fields on the screen are cleared and the Annual
Premium and Monthly Premium fields are removed from the screen.
Annual