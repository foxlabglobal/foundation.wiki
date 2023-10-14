## Unable to resolve reference 'UnityEditor.iOS.Extensions.Xcode' on Windows

https://github.com/googlesamples/unity-jar-resolver/issues/412

> For quick fix, you can install "iOS Build Support" module from Unity Hub. That fixes the issue.


## Non-secure network connections disabled in Player Settings

- Non-secure network connections disabled in Player Settings
   - at UnityWebRequestAsyncOperation UnityEngine.Networking.UnityWebRequest.SendWebRequest()


- InvalidOperationException: Insecure connection not allowed
   - System.InvalidOperationException: Insecure connection not allowed
UnityWebRequestAsyncOperation UnityEngine.Networking.UnityWebRequest.SendWebRequest()

![image](https://user-images.githubusercontent.com/44673303/208607624-f6b4ac86-dc0d-4d69-9035-a461394bc17c.png)

> How to fix
>
> Open `Project Setting` > `Player` > `Oher Setting` > `Allow downloads over HTTP`
>
> Change value from `Not allowed` to `Allowed in development builds`
>
> ![image](https://user-images.githubusercontent.com/44673303/208608525-d500e01b-34c1-474b-83c0-c527b4734777.png)

## Theme native popup

<p style="text-align: center;"><img src="https://github.com/pancake-llc/foundation/assets/44673303/60e3f0a0-b93d-4173-9431-48337d207541" width="600" alt=""/></p>

When you see your native popup looks like this, the reason is because the theme is specified in the AndroidManifest.xml file

> <application android:theme="@android:style/Theme.NoTitleBar.Fullscreen">

You can delete it or change it to

> android:theme="@style/UnityThemeSelector"

Unity's default AndroidManifest file will use `android:theme="@style/UnityThemeSelector"` but in some cases it is changed by 3rd parties so please check again.

Result after change :

<p style="text-align: center;"><img src="https://github.com/pancake-llc/foundation/assets/44673303/a8bfa230-e7fc-40df-9c95-15a8a41c0d42" width="600" alt=""/></p>



