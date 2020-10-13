## Requirements Specification

The software provides an interface to a data file. The fields to be displayed
will be specified in a configuration file.

There will be a GUI to accept data entries. The GUI provides functionality to
add and search for entries. Each record has an IdNumber, which will be used
to identify the record. All fields are optional.

Add: All fields will be entered in the GUI. Entries will be appended into
the data file.

Search: The software searches for a particular record based on the IdNumber.
The option to return all records matching an IdNumber or to return only the
first record that matches should be given in the config file.


Data file

The data file is plain ASCII, semicolon separated file. One record
occupies one line. The name of the data file will be mentioned in the
config file.

