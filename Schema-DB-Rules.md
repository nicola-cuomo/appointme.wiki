# Table Prefix
The prefix of the tables establish the typology:
* det = Details Tables some as Products, Clients ...etc
* conf = Configurations Tables
* inv = Invariable Tables - some as DropdownListValue, Continent ...etc
* 
...

# Table Suffix
The suffix "line" of the tables establish the link (Header/Rows) with another table:
Example: invoce and invoice_line, order and order_line

# Terminology
* The tables and the columns must be written in english
* The tables and the columns must be written with underscore character between 2 or more words
* The tables must not be written in plural
* the boolean columns must be written with "is_" prefix
* the id coulmns must be written "id"
* the foreignkey columns must be written with NAMETABLE_id
 