# This is a guide to Download and setup Docker

## Step 1 : Download and Install Docker from [here](https://docs.docker.com/get-docker/)

<img title="image 1" alt="Alt text" src="/Screenshots/Screenshot 2023-07-12 123443.png">

## Step 2 : Search "Docker Dekstop app in the search bar
* `Throws error` - "Docker desktop denied you must be  in Docker Users group"


## Step 3 : To troubleshoot above error. Go to windows power shell from search,right click and click on run as administrator
* `Type in the following`

```sh
Add-LocalGroupMember -Group 'docker-users' -Member ('Username','Administrators') –Verbose
```


## Step 4 :

### Sign out of your windows account and sign back in 


## Step 5 :

### Search Docker app in the Search bar

* `Throws error` - "Failed to start docker engine"

<img title="image 1" alt="Alt text" src="/Screenshots/Screenshot 2023-07-11 095550.png">

## Step 6

### To Troubleshoot : follow [here](https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package)


## Step 7 : Test if it works by trying out a hello-world container

<img title="image 1" alt="Alt text" src="/Screenshots/Screenshot 2023-07-11 104712.png">
<img title="image 1" alt="Alt text" src="/Screenshots/Screenshot 2023-07-11 104721.png">

