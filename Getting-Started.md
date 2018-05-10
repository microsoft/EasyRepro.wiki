# Getting Started with EasyRepro

## Prerequisites
 -	Visual Studio 2015 or 2017
 -	Supported Operating System (Windows 7 / 8 / 8.1 / 10 or Windows Server 2008 / 2008 R2 / 2012 / 2012 R2)
 -	Supported Dynamics Organization (8.1.X / 8.2.X / 9.0.X)
 -	Chrome Browser

## Clone the EasyRepro repository to Visual Studio

1. Navigate to the [**GitHub Microsoft/EasyRepro** library](https://github.com/Microsoft/EasyRepro)

1. Click on the **Clone or Download** button

1. Choose the **Clone with HTTPS** option 
   1. Copy the Git web URL (https://github.com/Microsoft/EasyRepro.git)
	>Note: Alternative options available are **Open in Desktop (GitHub Desktop)**, **Download ZIP**, or **Open in Visual Studio**


1. Open Visual Studio
   1. From the menu bar, click on **Team**
   1. Click **Manage Connections**
   1. In **Team Explorer**, under **Local Git Repositories**, select **Clone**
   1. Enter the URL of the Git repo from Step 3.1
   1. Choose a local folder to store the Repo and click **Clone**
   1. Wait for the clone process to finish
		

1. In **Solution Explorer**, click on the **Solutions and Folders** button, then select the **UIAutomation.sln** solution
   1. Wait for the solution to finish loading

## Executing a Sample Test

6. From **Solution Explorer**, expand the **Microsoft.Dynamics365.UIAutomation.Sample** project
		
1. Open the **app.config** file and input the following details for accessing the desired Dynamics 365 org
   1. OnlineUsername
   1. OnlinePassword
   1. OnlineCrmUrl
		
1. In **Solution Explorer**, right-click on **Solution 'UIAutomation'** and select **Build Solution**
		
1. From the menu bar, click **Test**, click **Windows**, then click **Test Explorer**
		
1. From **Test Explorer**, select the test **WEBTestCreateNewAccount**
   1. Right-click and choose **Run Selected Tests**
		
1. Congratulations! You've successfully created an Account record in Dynamics 365 using the Automation APIs