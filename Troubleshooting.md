## Before you start!

We're sorry you're running into issues! Please keep in mind before you continue that we are volunteers, and don't get paid to do such. As such, you should be aiming to help us as much as possible by making detailed descriptions of your issues, and sending the full files if requested below. **Please do not send screenshots of the required logs, as this can hide the information necessary to diagnose problems.** 

## How to report errors

Please **send** any/all necessary log **files** (**not** as screenshots) to us. If you are building from the source it will be in `MQReawaken\Init\bin\Debug\Logs`. Else, if you're using a standalone build, it will simply just be in the `Logs` folder. If there are multiple, you can right-click this folder and then use `Compress to zip file`, and send this. Please also send the output log of the original game itself, which can be found in `game/[GAME]_Data/output_log.txt`. Both these logs are vital for us to diagnose your support query.

![image](https://user-images.githubusercontent.com/51069105/221075192-0afec479-9250-4a28-8ca4-a643de84885b.png)
![image](https://user-images.githubusercontent.com/51069105/221075364-b78396c2-dfad-4ab8-badb-59b83fa4e6af.png)

## How to clean the project, to revert anything you've done

All the files stored for the server for the project can be found in `MQReawaken\Init\bin` (view this in your File Explorer, as it won't show up in Visual Studio). Please delete this folder, if you ever run into issues, as it will rebuild everything.

You may also want to run the `clearWebCache` command if you are having any issues with the assets not loading.

![image](https://user-images.githubusercontent.com/51069105/221075539-79083187-550c-40a2-8eba-15fbc5994222.png)

## Fixing dependency errors, for example, relating to Thrift

If you have any issues regarding dependencies, make sure you have added them ALL into your `MQReawakened/Dependencies` folder, as detailed [here](https://github.com/FeroxFoxxo/MQReawakened/wiki/Setting-Up-The-Development-Environment). If that doesn't work, find which project is throwing the errors, and then remove the related dependencies, by going into its "Dependencies" folder, right-clicking the DLLs causing the issue, and pressing "delete". Then press `Add Project Reference`, `Browse`, and re-add the dependencies you had removed. Make sure first that you use the dependencies from the 2014 version, as there can be idiosyncrasies between clients' code. An example of this process, and what your assemblies should look like, are posted below

![image](https://user-images.githubusercontent.com/51069105/217651738-e2436032-d6c3-4d30-b4e5-795774645406.png)
![image](https://user-images.githubusercontent.com/51069105/217651768-982cddfd-0e01-485a-9d0c-30af86758498.png)
![image](https://user-images.githubusercontent.com/51069105/217651796-272f577b-0537-4ec4-95b8-b099d0f23642.png)
![image](https://user-images.githubusercontent.com/51069105/217651842-0f5b1905-1676-4d1e-bb59-1ed7b017ce48.png)
