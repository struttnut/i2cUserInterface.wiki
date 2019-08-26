Welcome to the i2cUserInterface wiki!

Purpose: Give detailed explanation of functions contained within the DI_User_Interface library, and detail how to access and work with classes for the novice arduino user.

Explanation of initial setup and basic functions:

We first need to create an instance of the "User_Interface" class. This is just like defining any other variable, list the class name, and then give a name of you choice for this particular instance. We suggest something like this:

	`User_Interface UI;`

From now on, all functions of the User_Interface class can be accessed using the dot syntax. Type the name of the class instance, followed by "." and then the function name. An advanced program editing platform will auto suggest function names after typing the "."

The first critical step after declaring our User_Interface class is to assign the addressess of the LCD screen and keypad on the I2C bus. To do this we will use the "init" function which is defined in the User_Interface.h file as follows:
	
	init(int lcd_address, int kpd_address)

To use this function we need to place something such as the following, unside our setup function:

	UI.init(0x27,0x20); 

	Where "UI" is the name of the User_Interface class we defined in our first step.
		"0x27" is the address of the LCD - note this is the typical address and will likely be used for all first time users.
		"0x20" is the address of the keypad - note this is the typical address and will likely be used for all first time users.

This completes the setup of you User Interface! Now we can have some fun!


Let's use the 'disp' function to display some characters to the LCD screen. This function has two definitions in the "User_Interface.h" file, which appear as follows:

	void disp(int row, char pos, String toBeDisplayed); 
	void disp(int row, char pos, float toBeDisplayed); 

As we can see the only difference is the toBeDisplayed input is overloaded for both String and float variable types. This simply means you can use the same function to display both characters and numbers.
Here's our example, which will display the words "Hello World" centered on the second row of the LCD screen:

	UI.disp(2,'C', "Hello World");

Where "2" is which row is selected, we can enter 1, 2, 3, or 4.
	'C' is how we want to justify, we can use 'l' or 'L' for left justified, 'c' or 'C' for centered, or finally 'r' or 'R' for right justified.
	"Hello World" is the text we want to display to the LCD screen.

Note, care must be used in selecting where we put the text and how long the text is. This function will not account for any text already displayed on the screen. This function will overwrite what is currently on the screen. Additionally, if the text you wish to display is wider than the width of the screen, it will be truncated to fit.

The 'disp' function above represents a simplified, higher level function for LCD manipulation. If prefered, you can access the more typically used 'LiquidCrystal' functions for LCDs which are contained within the 'lcd' member of the UI class.
For instance, a handy way to clear the LCD screen:

	UI.lcd.clear();

In this way, all the functions of the LiquidCrystal_I2c library included with this library package, can be accessed with the 'UI.lcd.' syntax

For basic interaction with the Keypad, similar methods are employed by using the 'kpd' member, and the functions contained within the 'i2ckeypad' library included with this library package.
For instance, to get the instantaneous state of the keypad we can employ the following:

	value = UI.kpd.get_state();

Alternately, if we want to wait for a keypress:

	value = UI.kpd.get_key();

A handy use of the 'get_key' function, is that it will emulate an extended keypad, where holding a keypad button in for over 3 seconds, returns a unique value compared to a short press. This essentially doubles the number of keys on the keypad.


Finally we will outline the built in menu types included in the 'User_Interface' class. These powerful functions combine most of the simple functions outlined above into ready to use menu type functionality to kick your project into high gear.

Most likely the first menu type you'll use is the 'modeMenu'. The 'modeMenu' will display a list of modes to be selected by a user, and returns a string value representing which mode the user has selected. There's a few additional code lines needed to fully implement the function:
	

	//Place these two lines in the declaration section of your program:

	char *mode_names[] = {"Mode1","Mode2","Mode3","Mode4","Mode5"}; //replace the items in quotes with the names of your custom modes. You can have as few or as many as you'd like.

	const int num_modes = sizeof(mode_names)/sizeof(mode_names[0]); //automatically determines size of array, no need to adjust


	//Place this line in a loop
	main_mode_selection = UI.modeMenu(mode_names,num_modes);

Note, the 'mode_names' and 'num_modes' variable names can be changed to anything as you desire, as long as the same names are passed to the modeMenu function.

All thats left to do is to add some 'if' statments to perform the needed actions depending on which mode is selected. For instance;
	
	if (main_mode_selection == "Mode1")
	{
		//do this - insert your functionality here
	}
	else if (main_mode_selection == "Mode2")
	}
		//do this - insert your functionality here
	}
	...
	...
	...
	else if (main_mode_selection == "Mode5")
	}
		//do this - insert your functionality here
	}
	

Often a program will have several variables which are used as settings that might need to be adjusted during runtime. The 'settingMenu' is helpful in adjusting these on the fly. It can easily be included into the modeMenu functionality as one of the modes.
Implementation is similar to above:

	//Place these three lines in the declaration section of your program:
	char *setting_names[] = {"Setting1", "Setting2"}; //replace the items in quotes with the names of your custom settings. You can have as few or as many as you'd like.

	float setting_vals[] = {70, 180}; //These values are the defaul settings and correspond in postion to the setting names above, for instance you can condiser that Setting1  = 70 and Setting2 = 180
	
const int num_settings = sizeof(setting_vals)/sizeof(setting_vals[0]); //automatically determines size of array, no need to adjust


	//Place this line when you're ready to adjust settings:
	UI.settingMenu(setting_names,setting_vals,num_settings); //change the settings

Now to actualy use the settings in your program, you would access them from them the setting_vals array such as this

	value = setting_vals[1]; // from the example above, value = 180, unless changed by user during runtime

If instead you only need a single value input from a user, you can use the 'inputMenu' function:

	value = inputMenu("Enter a value");

This will wait for a user to enter a value, the value will then be available via the 'value' variable.

If you'd like to present the user with a informational screen and wait for thier confirmation then you can use the 'infoScreen' function:

	infoScreen("Enter an informational string here"); //Note this will format your message as a paragraph over multiple lines breaking between words as needed, beware if your message is too long it will be truncated. 

Finally if you'd like to present real time data to the user, you can use the 'statusScreen' function:

	//Place these three lines in the declaration section of your program:
	char *status_names[] = {"Val1", "Val2"};

	float status_vals[] = {1.0, 2.0};

	const int num_stats = sizeof(status_vals)/sizeof(status_vals[0]); //automatically determines size of array, no need to adjust


	//Place this line when you're ready to view the status:
	UI.statusScreen(status_names,status_vals,num_stats);

Note you will need to put the call to the statusScreen function within a loop that updates the 'status_vals' array. The actual refresh rate of the screen can be adjusted via the 'refresh_rate' variable of the 'User_Interface' class:

	UI.refresh_rate = 1000; //sets the screen refresh rate to 1000 miliseconds (1 second). If this value is set too low, then the screen will not be able to keep up and will not display properly.

Finally the 'User_Interface' includes two functions dealing with the built in EEPROM, to store settings between power on and power off events. This way if your program requires input from a user, that input can be restored at a later session.

In general use, you call the 'EEPROM_Save_Settings' function after the settings have been updated, (after using the 'settingMenu' function for instance):

	UI.settingMenu(setting_names,setting_vals,num_settings); //change the settings
	UI.EEPROM_Save_Settings(setting_vals,num_settings); //save the settings to EERPROM

Note the user will be prompted to save the settings, if they don't then upon power up of a new session the settings would be reverted to the default values, or to the values on EEPROM when then the 'EEPROM_Read_Settings' function:

	 UI.EEPROM_Read_Settings(setting_vals,num_settings);//Read the values from EEPROM

It is recommended to have this function called at the beginning of your program.

Note, both of the EEPROM functions have an optional third parameter that specifies what EEPROM address to start from. This can be useful if you have other EEPROM manipulations in your program. Additionally, the 'EEPROM_Save_Settings' command will return the next available address.

Advanced users are encouraged to review the .h and .cpp files for a behind the scenes look of the functions.

And all users are encouraged to review the included comprehensive examples which demonstrates the speed at which a user friedly interface can be constructed. Feel free to use an exmaple as a starting point, and modify to suit your particular needs.

Thanks!

	
