# Welcome to the Assignment-cet2007 

This is the wiki page for my project 
## Project Purpose
The main focus of this project is to create a robust network device manager system.
## Key Features design and techniques used:
There are various key features implemented such as interfaces, inheritance, searching algorithm, sorting algorithm, singleton design pattern, file handling and data persistence. The system also has xml documentation enabled to help people who read the code understand how the system works.
## Class overview
Class have played a vital role in the development of this system. The system implements 6 key classes which will be described below.
### Manger

This class will contain the basic user interface giving the user options on what they would like to do within the program meaning it will link most of the core functionality into one area of the system. This class is one of the most important classes in the entire project so it must be robustly tested to ensure everything links together and works effectively. This class only has one method which will will print the menu to the console and validate the menu options.

### FileSystem

This class will be mainly used for the json files and will set up and control the file handling of devices to a json file as and when they are manipulated and changed within the system. There should only ever be one file created to store the devices.
The main methods in this class are vital to ensure the json file system runs effectively.

1.	This will add devices from the system to the file
2.	This will load the file into the system to be deserialized and read to the console
3.	This will check the file exists within the system and create one if it doesn’t.

### Device

The device class alongside status provide the core functionality within the system and will link to a list which will then be stored in a Json file and contain all device info, there may also be multiple interfaces involved with this class to allow specific actions to be carried out such as sorting items within the list. This class is also a sub class (child) of the Status class.

### Status

This class will be responsible for setting up the status of devices. Status is very important as it means (if it was a live network system) device status plays a vital role as offline devices may impact users as if a server goes down then multiple devices may depend on that server. This is a parent class of device as all devices must have a status to function

### Logger 

The main purpose is to implement a logger to log key system events to a text file. It uses the singleton design pattern meaning that only one instance of this class can be made. The log method will be responsible for writing logs to the text file, and the class follows a singleton design pattern meaning the class only has one instance that can be accessed globally.

### MenuFunctionality

This class provides functionality to the system with all the main methods corresponding to a menu option. This is the biggest class but implements the most features.

## Testing and debugging:

During the development debugging was a key aspect to ensure key features were implemented to a high standard. Alongside the main program there is 4 unit test files that include 6 individual unit tests of which 5 pass.
### Object sorting

Sorting objects is a key aspect of the final solution so it is important that it is implemented to a high standard. The main tests involve testing the compare to method within the device class which also involves the use of an interface. There is 3 possible outcomes when comparing two objects/ values each should return a value we can test:
*  Objects are same = 0
* Current object is less than the one your comparing = -1
* Current object is greater than the one your comparing = 1

### file handling 
This is a very basic test to see if a file exists on the system and is testing the FileExist method within the FileSystem class. This test always fails and I don't know why when the file definitely exists.

### check device testing

The check device method checks to see if the list is 0 and has a comparison within it so that when the list is empty the user is prompted to add a device there, I have designed the unit test to check that 0 is produced when the list is empty.

### logger testing

This test simply tests that the log system works effectively.