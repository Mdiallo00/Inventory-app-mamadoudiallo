# inclass15

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.


# ENHANCED FEATURES IMPLEMENTED
In this project, I implemented two enhanced features: a Dashboard and a search & Filter system. The Dashboard provides real-time insights into the inventory by displaying
the total number of items, the total value of all products, and a list of out-of-stock items. The search & filter feature allows users to quickly locate  inventory items by typing
keywords into a search bar. Bothe features ar fully functional with Firebase Firestore, ensuring that any updates made to the database are instantly reflected in the app.

# HOW TO RUN THE APP
To run the inventory Management APP, first open the project folder in Visual Studio code or your preferred IDE,and make sure that Flutter and Firebase CLI are correctly installed on  your system.
Connect the Flutter project to Firebase by running the command "flutterfire configure", and ensure that the Firestore database is enabled in your Firebase console. Next, execute the command "flutter pub get" to 
install all the required dependencies, including "firebase_core" and "cloud_firestore". Once everything is set up, run the app on an emulator using the command 'flutter run' . After launching, you can add, edit, or delete
,use the search and filter feature to navigate through the inventory, and view detailed insights on the Dashboard screen.
