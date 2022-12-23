
LEADERBOARD

- install package [playfab](https://github.com/pancake-llc/playfab)
- install package [ios login](https://github.com/lupidan/apple-signin-unity) (optional if you build for ios platform)
- config setting via menu item `Tool/Pancake/Playfab`
  ![image](https://user-images.githubusercontent.com/44673303/193963879-16e7337d-3ebe-42b2-a700-feff49f1f1b0.png)
- in tab [API Features] enable `Allow client to post player statistics`
- in tab [Client Profile Options]
    - in `Allow client access to profile properties` enable `Display Name`, `Locations`, `Statistics`
    - in `Allow client access to sensitive profile properties` enable `Linked accounts`
<img width="947" alt="client profile options in playfab title setting" src="https://user-images.githubusercontent.com/44673303/200122264-c5536d05-98c6-411b-b204-1342d65d196b.png">

- install sample leaderboard via PackageManager. You also need to install the package [ui effect](https://github.com/mob-sakai/UIEffect.git) to run correctly
- in sample leaderboard has already config file, select `GameServiceSettings` in folder Resources to active setting
- use `Update Aggregation` menu in menu context of PopupLeaderboard to create table leaderboard for 240 countries just do this once

![Screenshot_2](https://user-images.githubusercontent.com/44673303/209312408-ef4ffe1e-f780-4622-b0d8-274ffe1a86a1.jpg)

- replace the code in `#if region replace your code` with your own code to manage popups the way you want
- for update score to leaderboard when first time you enter name completed. Example you can find in class `ButtonLeaderBoard` using `valueExpression`

```c#
GetComponent<ButtonLeaderboard>().valueExpression += () => UnityEngine.Random.Range(1, 100);
```

- when you want update score of user in leaderboard you can you method `UpdatePlayerStatistics`

```csharp
int newScore = 100;
AuthService.UpdatePlayerStatistics("name_table", newScore); 
```
