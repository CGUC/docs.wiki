# Skybunk Documentation
Skybunk is a social application used in University Residences in order to help facilitate community. Originally built for use in Conrad Grebel University College, Skybunk is available to any residence.

***
Skybunk is composed of the following components, each self-contained in their own repository.
|Repository|Description|
|----------|-----------|
|[skybunk-server](https://github.com/CGUC/docs/wiki/Server-Development-Setup)|NodeJS/Express server for an individual residence |
|[skybunk-mobile](https://github.com/CGUC/docs/wiki/Mobile-Development-Setup)|React-Native mobile application, as seen in the app stores|
|[skybunk-web](https://github.com/CGUC/docs/wiki/Web-Development-Setup)|The React application, available at https://skybunk.xyz|
|[auth-server](https://github.com/CGUC/docs/wiki/Authentication-Server)|NodeJS/Express server that directs a user to the approriate residence server based on their login credentials |
|[state-manager](https://github.com/CGUC/docs/wiki/State-Manager)|Shared front-end state and logic for both mobile and web|
|[admin-tools](https://github.com/CGUC/docs/wiki/Admin-Tools)|A set of tools for admins to manage their server, available at admin.skybunk.xyz|

## Architecture and Usage flow
#### User Registration
![image](https://user-images.githubusercontent.com/6520243/75836563-44d98000-5d90-11ea-826c-577ef3434292.png)
![image](https://user-images.githubusercontent.com/6520243/75836619-7b16ff80-5d90-11ea-885b-e85f54b570fd.png)

#### User login and authentication
![image](https://user-images.githubusercontent.com/6520243/75836678-a568bd00-5d90-11ea-9934-6841704049ed.png)
