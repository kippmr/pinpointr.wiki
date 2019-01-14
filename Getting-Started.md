Brief instructions on setting up the development environment, running apps locally, training the model, and deploying to the server

## Contents
1. <a href="#pre">Prerequisite Software</a>
1. <a href="#dev">Launching Dev Environments</a>
   1. <a href="#backend">Launch Backend and Website Locally</a>
   1. <a href="#android">Launch Android App Locally</a>
   1. <a href="#database">Access Database Locally</a>
1. <a href="#train">Training TensorFlow Model</a>
1. <a href="#deploy">AWS Deployment</a>

<a name="pre" />

## Prerequisite Software
List of software and dependencies required to create a successful dev environment:

* [Visual Studio 2017 Community](https://visualstudio.microsoft.com/downloads/) (running backend locally)
  * [AWS Toolkit for Visual Studio 2017](https://marketplace.visualstudio.com/items?itemName=AmazonWebServices.AWSToolkitforVisualStudio2017) (optional, required for deploying)
  * [.NET Core 2.1.7 SDK](https://dotnet.microsoft.com/download/dotnet-core/2.1) (optional, required to run backend locally from CLI)
* [Node.js](https://nodejs.org/en/) (running website locally)
* [pgAdmin4](https://www.pgadmin.org/download/) (connecting to db locally)

Download and install the above listed software, all other dependencies will be built when ran via NuGet and NPM package managers

<a name="dev" />

## Launching Dev Environment

<a name="backend" />

### Launch Backend and Website Locally
The backend and website is ran locally inside of Visual Studio by the following steps:

1. Clone the repository
```bash
git clone repo
```
2. Contact @kippmr to get the appsettings.json file for the database login credentials
```bash
mv /appsettings.json /repo/solution/pinpointr/pinpointr
```
3. Open the solution file in Visual Studio located at "repo/solution/pinpointr/pinpointr.sln"
4. Once the solution is opened click Build -> Build Solution
5. After build completes, click Debug -> Start Debugging

The website will now launch to https://localhost:5001/

View and test the API by adding [/swagger](https://localhost:5001/swagger) to the end of localhost:5001

<a name="android" />

###  Launch Android App Locally

<a name="database" />

### Access Database Locally
Database is accessed by connecting to the host in pgAdmin4 following these steps:

1. Run pgAdmin4
2. Click "Add New Server"
3. Under "General" tab enter a name, ie. "pinpointr"
4. Under "Connection" tab fill out Host/Port/Username/Password according to appsettings.json file, alternatively ask @kippmr for login credentials
5. Check "Save Password"
6. Click "Save"

<a name="train" />

## Training TensorFlow Model

<a name="deploy" />

## AWS Deployment
**To deploy successfully you must get AWS login credentials from @kippmr**

Installing the AWS Toolkit SDK in Visual Studio allows deployment by the following steps inside Visual Studio:

1. Right click pinpointr in the Solution Explorer -> Publish to the AWS Elastic Beanstalk
2. Use default account profile, Change Region to US East (Ohio)
3. Click "Redeploy to an existing environment" and pinpointr-dev
4. Click "Next" then "Finish"
5. Deployment can be confirmed at http://ec2-18-218-251-46.us-east-2.compute.amazonaws.com

_If for some reason you need to log into aws console, contact @kippmr_