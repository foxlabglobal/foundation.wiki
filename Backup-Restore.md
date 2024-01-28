### What

Backup and Restore dữ liệu lưu trữ trên Cloud Của UnityGameService (UGS)

### Setup

1, First, open the Wizard window and select the GameService menu. Here you need to install the CloudSave Package

After installation it will look like this

![image](https://github.com/pancake-llc/foundation/assets/44673303/894d0088-a47c-4496-a7c6-302cc505e8e8)

2, Then you need to install GPGS (Google Play Game Service) if the platform is Android, Install Apple Sign-In if the platform is iOS

3, For Android you need to set Credential on google cloud console, you can see how to create credential [here](https://pancakellc.com/p/login-playfab-v%E1%BB%9Bi-google-play-game-service/#t%E1%BA%A1o-credentials) or [here](https://forum.unity.com/threads/tutorial-authentication-with-google-play-games.1409151)

Next we will perform setup for Google Play Games in Unity. Turn on the settings panel via menu `Window` > `Google Play Games` > `Setup` > `Android Setup`.

![image](https://cdn.jsdelivr.net/npm/yenmoc-assets@1.0.81/img/gpgs-settup.jpg)

Resource definition you get from the Google play console using the Get Resources button

![image](https://cdn.jsdelivr.net/npm/yenmoc-assets@1.0.81/img/get-resource.jpg)

Client ID will fill in the Client ID of the Web Application

4, Setup Authentication Provider

![image](https://github.com/pancake-llc/foundation/assets/44673303/e63fa058-1ff2-4764-a4e7-75194cfe7f6a)
