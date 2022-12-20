# Non-secure network connections disabled in Player Settings

- Non-secure network connections disabled in Player Settings
   - at UnityWebRequestAsyncOperation UnityEngine.Networking.UnityWebRequest.SendWebRequest()


- InvalidOperationException: Insecure connection not allowed
   - System.InvalidOperationException: Insecure connection not allowed
UnityWebRequestAsyncOperation UnityEngine.Networking.UnityWebRequest.SendWebRequest()

![image](https://user-images.githubusercontent.com/44673303/208607624-f6b4ac86-dc0d-4d69-9035-a461394bc17c.png)

## How to fix

Open `Project Setting` > `Player` > `Oher Setting` > `Allow downloads over HTTP`

Change value from `Not allowed` to `Allowed in development builds`

![image](https://user-images.githubusercontent.com/44673303/208608525-d500e01b-34c1-474b-83c0-c527b4734777.png)
