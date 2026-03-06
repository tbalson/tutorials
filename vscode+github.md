# This is a guide to integrate Visual Studio Code and GitHub for Windows 11

## Step 1 : Install python from [here]( https://code.visualstudio.com/)

<img title="image 1" alt="Alt text" src="/Screenshots/screenshot1.png">

## Step 2 :  Create a folder to store all your files in your Users Folder

## Step 3 : Download Git [here](https://git-scm.com/download/win)
### Select the 64-bit Git for Windows Setup option

<img title="image 4" alt="Alt text" src="/Screenshots/Screenshot 2023-07-12 121018.png">

## Step 4 :

### Download the GitHub extension on Visual Studio code : GitHub Pull Requests and Issues
<img title="image 5" alt="Alt text" src="/Screenshots/Screenshot 2023-07-10 155632.png">

## Step 5 :

### Login to your GitHub account on  Visual Studio Code

### Click on the GitHub icon as indicated to login and give authority to Visual Studio Code to access GitHub
<img title="image 6" alt="Alt text" src="/Screenshots/Screenshot 2023-07-10 160559.png">

## Step 6

### Clone  your GitHub Repository : Go to Source Control on the left panel of VS Code and click on the three dots of your folder name.
- ### Click on Clone.It will ask for a repository URL. Follow the below steps :
- ### Go to your GitHub Repository,click on the green button that says <>code,copy the https link.
- ### Paste the copied link on Visual Studio Code's clone option

<img title="image 7" alt="Alt text" src="/Screenshots/Screenshot 2023-07-10 162252.png">

## Step 7
### To commit,push,pull etc go to Source control and click on the three dots.
### To directly commit changes select the file and save your changes and click on commit with an option to add a message.
### For the first time, you will get an error while trying to commit changes.
- In this case, open your windows command prompt, go to the path of your downloaded Git application folder.
- Run the following commands : 
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

<img title="image 8" alt="Alt text" src="/Screenshots/Screenshot 2023-07-10 163150.png">

