## How to build the project on a computer running Windows 11 24H2 using Visual Studio 2022

### Getting a copy of Visual Studio 2022

We will need to download Visual Studio, so go a head and visit [the official website](https://visualstudio.microsoft.com/downloads/) and download the installer from Microsoft. We can download the Community edition, assuming, that you aren't an enterprise or any other special entity.
![Screenshot 2025-05-29 064604](https://github.com/user-attachments/assets/76d6822b-43af-4e36-a9e9-58e8e3447cb0)

Open up the installer, select Desktop development with C++ and Install the package.
![Screenshot 2025-05-29 064823](https://github.com/user-attachments/assets/922d5afc-4518-4730-98e4-0daab7893424)

On the first start up, we can either log in or skip the step for now. We want to clone a repository next.
![Screenshot 2025-05-29 070959](https://github.com/user-attachments/assets/18b29d6f-32db-4c55-b2f6-98a397ed234c)

Enter the current link for this project and choose the path you want want to work with, I went with the default.
![Screenshot 2025-05-29 071015](https://github.com/user-attachments/assets/8f9980bd-4f68-4f91-8af3-dbea029e11e8)

### Get a copy of JUCE framework.

We can close the Visual Studio for now, after we cloned the repository to a local drive. We will need a copy of JUCE. To get one, visit [their website](https://juce.com/) and download a Windows Build. I downloaded it from their [GitHub Repository](https://github.com/juce-framework/JUCE)

![Screenshot 2025-05-29 071134](https://github.com/user-attachments/assets/a52a1148-6521-4c05-b737-fd77ec1bf3c7)
![Screenshot 2025-05-29 071147](https://github.com/user-attachments/assets/b69165de-be24-4ad4-b157-8af6b997e2e5)

Go ahead and extract the .zip file we just downloaded.
![Screenshot 2025-05-29 071329](https://github.com/user-attachments/assets/7a806ec9-e832-473f-b763-6a4fe10a1891)

I recommend moving the extracted folder to `C:\` for simplicity.
![Screenshot 2025-05-29 071348](https://github.com/user-attachments/assets/4e932977-2540-428c-977f-d0f4589bbf87)

If you have a copy of the VST 2 SDK, I recommend to copy it to the `C:\` as well.
![Screenshot 2025-05-29 072353](https://github.com/user-attachments/assets/5307a5a1-59e9-4f67-a34b-d319a1c8e7a2)

Let's open up the JUCE folder and run `Projucer.exe`
![Screenshot 2025-05-29 072452](https://github.com/user-attachments/assets/abe4fe14-37a9-4ee1-b420-c24a7e04bf82)

And configure the Projucer for the VST 2 SDK
![Screenshot 2025-05-29 072531](https://github.com/user-attachments/assets/9d13f1ad-fe44-4c67-b7ad-f0af6109232d)

We can then close the dialog and we are ready to open the project

### Opening and compiling the project

Go ahead, and open the .juicer file in the project folder, and open the Visual Studio through Projucer. If it prompts you with a dialog, what application to open it with, Select Visual Studio 2022.
![Screenshot 2025-05-29 072612](https://github.com/user-attachments/assets/c261a6ea-c958-4e36-a1dc-9e70a2672e2c)

We then select that we want a Release build.
![Screenshot 2025-05-29 072741](https://github.com/user-attachments/assets/11eece85-4bc4-483f-af35-85cca6bbb49a)

And build the project. It may take some time, depends on your hardware. (May take from couple seconds to couple minutes.)
![Screenshot 2025-05-29 072816](https://github.com/user-attachments/assets/d56d2ec6-1a4a-4152-9c79-121a295e2b27)

And you should be greeted with successfull build.
![Screenshot 2025-05-29 080630](https://github.com/user-attachments/assets/84b92035-e0a9-4e32-b603-e24ae758c53d)

And now it's time to check out our builds located at `Builds\VisualStudio2022\Bin` and do, whatever we need to do with them.
![Screenshot 2025-05-29 080651](https://github.com/user-attachments/assets/69d6f873-ef8f-4ea0-a043-a0c3855fceba)




