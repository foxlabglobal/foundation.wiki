### Greenery using compute shaders to generate the geometry And it's possible to paint on everything that has a collider, but terrain is more convenient as the system can sample the surface color more easily. 

### Usages

- Create empty 3d scene
- Create plane object to represents the ground

![image](https://github.com/pancake-llc/foundation/assets/44673303/6defa2cc-50dc-4ecd-a2a6-931199e873fd)

- Open Greenery scene tool 

![image](https://github.com/pancake-llc/foundation/assets/44673303/8afc3098-0077-4bc1-86ae-2b9a1eddc684)

- A simple scene tool will display at bottom 

![image](https://github.com/pancake-llc/foundation/assets/44673303/a6808cdf-e0b8-420e-9527-cefa8cace5bb)

- Click button create to create new `GreeneryManager` if you not had any greenery manager in scene

![image](https://github.com/pancake-llc/foundation/assets/44673303/3a964b40-a884-4cdb-b358-486f771934aa)
![image](https://github.com/pancake-llc/foundation/assets/44673303/67d5d919-2d4f-4fe2-bfdc-3a48f4629606)


- Create `GreeneryInstance` asset via `RightClick` > `Create` > `Pancake` > `Greenery` > `GreeneryInstance`

![image](https://github.com/pancake-llc/foundation/assets/44673303/cf8eba54-6955-46cd-aa25-ed0219130485)

Name it Tree and you will have an asset that looks like this :

![image](https://github.com/pancake-llc/foundation/assets/44673303/a1c06692-e6d3-4d61-bf34-335a8eebc90f)

- You need to fill in the `InstanceMesh` and `InstanceMaterial` parameters for `GreeneryInstance`. Here we will temporarily choose `cube mesh` provided by unity and create new material using shader `Greenery/GreeneryInstance`

![image](https://github.com/pancake-llc/foundation/assets/44673303/bdb8dac0-0ed3-48da-9091-b77af3adf96f)

`GreeneryIntance` now look like this

![image](https://github.com/pancake-llc/foundation/assets/44673303/b87cd9d7-ee4e-4bd5-b7b1-b32822817d88)

- Click button add in greenery scene tool to add `GreeneryInstance` setting 

![image](https://github.com/pancake-llc/foundation/assets/44673303/b7001c0d-afcc-48a9-bceb-472807fcd0ab)

now you can see `GreeneryInstance` in this pannel

![image](https://github.com/pancake-llc/foundation/assets/44673303/8cb0b5e2-fd7f-49c4-84d7-093c9f1b85a4)

- Select greenery instance you want use to brush and change setting in greenery scene tool now you can move mouse and click or drag left-mouse to brush

![image](https://github.com/pancake-llc/foundation/assets/44673303/0a01f93a-76f5-46d9-b244-8f3c1867350d)

- Hold ctrl and click or drag left-mouse to remove






