# Overview
The frontend of the site will be built using React v 18.2.0.  For style, we will be using React-Bootstrap 2.7.0.  To run the project you will need to follow the below steps. The IDE used for the onboarding example is Visual Studio Code, but you may use any IDE that you prefer. I would recommend if you have not already done so, apply for the JetBrains student pack at [this link](https://www.jetbrains.com/community/education/#students) and use Webstorm. Since JetBrains is not free after graduation, I will only show how to set up the free version of VS Code.

# VS Code Install
## Windows
* Download VS Code from this link:
  * https://code.visualstudio.com/
* Run the downloaded .exe file
  * Please refer to this guide if there are install issues:
    * https://code.visualstudio.com/docs/setup/windows
## Mac
* Download VS Code for Mac from this link:
  * https://go.microsoft.com/fwlink/?LinkID=534106
* Follow this guide for further Mac instructions:
  * https://code.visualstudio.com/docs/setup/mac

# VS Code Extensions
While extensions are not required to work on the project, they will likely make your life a lot easier.  Feel free to explore VS Code extensions and find any that may help you work more efficiently.  Some of the ones I find useful are:

* ES7 React/Redux/GraphQL/React-Native Snippets
  - Code snippets
* Prettier
  - Code formatter
* Bracket Pair Colorizer
  - Easier to see brackets

There are tons and tons of others so play around with your IDE and make it work for you.

# Node/npm/nvm Installation guide
* You will need to install Node and Node Package Manager (npm) to be able to use the React framework and many other dependencies.  
  * While you can install Node versions individually, it is recommended to use a version manager to be able to switch between versions quickly.
  * To accomplish this, we will use NVM (Node Version Manager).
  * Follow this guide for NVM installation steps on Windows, Mac, or Linux:
    * https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/
* Once NVM is installed, install the version of project's current node version 19.2.0 by running the following command in the terminal: ``` nvm install 19.2.0 ```
  * After the install, you will need to select the Node version to use by running the following command in the terminal: ``` nvm use 19.2.0 ```


# Running the program locally
To begin running the program locally, follow the below steps:
* Open VS Code
  * If you have cloned the git repository already, simply open the folder containing the client directory
  * If you have not cloned the repository, click the "Clone Git Repository..." option
![image](https://user-images.githubusercontent.com/51974523/208590277-781023d9-7a8e-42e9-91ae-668a46d6e65a.png)
    * Enter the URL of the repository into the provided area: https://github.com/cshangout/CS-Hangout-Website
    * Select a local directory that you want to store the project in.
  * Once saved locally, the project should open
    * If you receive popup asking to trust the authors, select "Yes" if you trust us.  If not, you won't be able to open the project and can probably stop reading the rest of this guide.
* With the project open in VS Code, you will need to install the required dependencies.  
  * Open up a terminal session and navigate to the client directory
  * Run the command ```npm install``` in the terminal <br>
![image](https://user-images.githubusercontent.com/51974523/208592843-bb3ffec8-1b8b-4e02-8385-22fcd5f5e739.png)
  * This will install all project dependencies specified in the package.json file
* Once all dependencies have been installed, you may run the program
  * Within the client directory, run the following command:
```npm start```
  * If successful, your browser should open and you should see the frontend displayed at the URL http://localhost:3000

# Project Structure
## Directory Structure
To simplify the layout of the React Components, we will create new directories for each component as they are created.  Since bootstrap will be used, we will seldom use our own .css files, so only create the file if needed for the component.  Our directory structure should look like:

| RootProject
  | src
    | Directory for component
      - Component.js
      - ComponentTests.js  
      - Component.css (optional)

In practice for a component called Header this would look like:
| RootProject
  | src
    | Header
      - Header.js
      - HeaderTests.js
      - Header.css

## File Structure and Naming Conventions
Keep in mind during development that React is made of potentially many components coming together to form a page, but there will be times when something you need to create doesn't fit specifically as a new component.  We may need a directory for helpers or something of the like.  When naming new files, please use the naming conventions detailed here:
* https://www.upbeatcode.com/react/react-naming-conventions/




