# Program Execution 
## Introduction page:
Upon executing the DPBosis.exe-program, the following window will be displayed:  
![Program introductory page](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%201%20-%20Program%20introduction%20page.png)  
The window that appeared is the program introduction page. Displayed on it is the program name and version, a brief description, the date and time, and options to save, continue or exit or to access the help file.  
  
Please follow these instructions:  
1. Press the *_Save_-button*. The following window should appear.  
![Save project](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%202%20-%20Save%20project.png)  
2. Type in a descriptive project-name and save it in a easy to find directory. All text output files (with extensions '.opa', '.ops', '.opt') will be saved under this this in the chosen directory.  
3. Press the *Continue-button*. The file-input page will now appear. 
  
## The file input page:
For the program to function as intended, a total of four files must be provided each containing necessary data for the program to execute successfully.  
![File input page](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%203%20-%20File%20input%20page.png)  
  
Please follow these instructions:  
1. An option is given on whether to input **thrust-time data** by using a file or alternatively by the user entering the information. If the **User-defined** radio button is clicked, the following window will be displayed:  
![User defined time-thrust option](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%204%20-%20User%20defined%20time-thrust%20option.png)  

2. Next you should input the number of lines in the user-defined time-thrust data after which you should click on the *OK*-button to continue. A data table for user input will appear in the lower right corner of the page as shown below:  
![User defined time-thrust data input](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%205%20-%20User%20defined%20time-thrust%20data%20input.png)  
3. The user is to enter the correct values and continue with the execution of the program.
4. If the **File input** radio-button is selected as opposed to the User defined radio-button in step 1 above, the thrust-time filename (with extension '.tf') should be entered in the *Edit text* on the display window.Alternatively, click on the *Browse* button to open the following window:  
![Browse for file input](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%206%20-%20Browse%20file%20input.png) 
 
Search for the file, select it and click *Open*.  
Please note that the filename including its extension must be maximum of 9 characters, otherwise the program will produce errors.  
5. Follow the same procedure for the '.trm', '.isp' and '.pe' data files.  
6. Click on the *Continue*-button. This should open the **parameter input** page.  
  
## The parameter input page:
On the parameter input page all the parameters required for the calculations must be provided by the user. These include physical parameters of the missile, burn rate data, nozzle dimensions, ambient pressures and temperatures, termination constants, etc.  
![Parameter input page](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%207%20-%20Parameter%20input%20page.png)  
  
Please follow these instructions:  
1. A choice must be made between using **polynomial burn rate data** or **Vielle's law**. Use the the drop-down menu in the top left corner for that. If Vielle's law is chosen, the Polynomial burn rate data section disappears:  
![Vielle's law option](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%208%20-%20Viell'es%20law%20option.png)  
Also, if instead the Polynomial burn rate data option is chosen it will display the window as shown below:  
![Polynomial burn rate data option](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%209%20-%20Polynomial%20data%20option.png)  
2. Input parameters, default values can be changed if necessary.  
3. For polynomial burn rate data choose the order of the polynomial using the appropriate popup menu.For an order of less than 5, the following will be displayed on the window that appears. Here C0 represents the constant while C4 is the highest order coefficient.   
![Polynomial data input (1)](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%2010%20-%20Polynomial%20data%20input%20(1).png)  
For an order greater or equal to 5, the following window will be displayed:  
![Polynomial data input (2)](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%2011%20-%20Polynomial%20data%20input%20(2).png)  
Coefficients have to be entered in the format shown, enclosed in square brackets. The number on the far left represents highest order coefficient while the number on the far right represents the constant.  
4. An option on whether to input the exit diameter or expansion ratio of the nozzle is provided. Choose one and enter the appropriate value.  
5. An option is provided either to work with the booster or the booster together with a sustainer.  
6. The user can also load in previously saved data. This enables the user to use the same parameter values that were used previously when the program was used, thus the user does not have to put in the same data twice. Click on *Load Data*. The following window should appear:  
![Load data](https://github.com/rjantjies/Program-For-Designing-Internal-Ballistics-Of-A-Rocket-Motor/blob/master/Images/Figure%2012%20-%20Load%20data.png)  
7. Click on *Calculate*. The output files – summarized output ('.ops'), tabulated performance data ('.opt') and tabulated areas data ('.opa') – as well as four figures (**time vs. thrust, time vs. pressure, time vs. burning areas and booster burning perimeter vs. web burnt**) are generated
