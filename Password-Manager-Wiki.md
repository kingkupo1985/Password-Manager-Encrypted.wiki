Password Manager Wiki

Project Goal:
To create a Standalone app that helps a user store their passwords or various websites and apps,plus help generate random passwords if needed for complex password requirements. Users can store their data, export a user securely, and import that user data to a new workstation 

Status:
The app is 95% functional currently the only function not working is user import.

Classes and their Purpose:
button_images.py - Dictionary with image file names
CustomButton.py - Controls our custom buttons
CustomGUIFunctions - GUI window common functions shared
DatabaseUserHandler.py - Checks if the database exists, if not creates the database and handles user creation
DatabaseDataHandler.py - Handles encryption and decryption of the stored passwords with websites
EncryptionManager.py - Handles Encryption and Decryption 
UserLogin.py - GUI Login Window
MainWindow.py - Main GUI window
UserManager.py - Handles Export/Import user Data

