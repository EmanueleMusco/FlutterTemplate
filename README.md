# FlutterTemplate
A global Flutter template that helps building faster your apps. Clone the template and you are good to go!

## How does it works? 

This project is a simple blank flutter project, but everything is already organised for you to build your app from the first moment you clone it. No worries about creating annoying directories to organize your workflow. They are already in!
Think about it as 3 layer app, the Data layer, the Core layer and the Presentation layer, so you keep your code clean, scalable and modular.

## How are they organized?

Everything just work as normal, you can even restructure the project as needed to fit your project requirements.

This repo contains 4 main folders and 12 subfolders that a blank flutter project does not contain:

1. Assets folder: It is meant to contain all your assets. You will find it in your root project folder and it contains:
    - fonts subfolder: a place where you can place all your downloaded fonts and use them in your app. You have to add them in your pubspec.yaml file. 
    - icons subfolder: you can paste here all the custom icons you want and use them directly into your app!
    - images subfolder: the most used one, the subfolder for all the images!

2. Core folder: this folder should contain all the main logic of the app. In this folder you have 2 subfolder and they are:
    - models subfolder: here you can find all the class you have to use in your application. For example, you want to make a social media app, here you have to create the User.dart model containing basic attributes like uid, name, email ecc..
    - repository subfolder: this subfolder is totally abstract and it define what the app can do with your datas contained in your models entities. Basically it contains all the method for your datas. For example, we create user_repositry and import the User.dart model to create 2 function like getUser and saveUser.

3.  Data folder: this is the folder that link the app to the backend. So if you have to migrate your project, just change this layer instead of changing everything. It contains 4 subfolders:
    - datasources subfolder: it contain the real data sources like Firebase, Sqlite, Supabase ecc... they talk directly to the backend.
    - models subfolder: is responsible for the transformation of your objects in json and finally in object and viceversa to talk with you backend api.
    - mappers subfolder: is used to convert datas between the layers. For example the UserModel in your data layer into the User in your core layer and viceversa.
    -reporsitory subfolder: here you can place the concrete implementation for the repository contained in your core layer. It use datasources for retriving datas, the mappers to convert them and finally returne to domain clean entities.

4. Presentation folder: this is the folder containing all the UI and the local state of the app. This layer is totally separated among the other 2. It will never know they exist!
    - components subfolder: Here you can place all the components you can create and re-use them. I will add some prefab components in future!
    - widgets subfolder: it is more complex than a simple single component, i meant this folder to be re-usable bigger part of a screen. Like an Hero section, you can use that in your Homepage an re-use it, it is made with more than one component usually.
    - screen subfolder: this is the folder that contains all your pages, like homepage, profile, settings, dashboard, whatever you want!
 

