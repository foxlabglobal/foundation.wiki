### What 

Visualize in the Editor Scene window useful information like name of gameObject, bounds of your game.


### Usages

+ Line
```csharp
DebugDraw.Line(Vector3.zero, new Vector3(5, 2, 3), null, Color.cyan * 0.25f, false);
```

![image](https://github.com/user-attachments/assets/f8ca10f8-194b-4b01-830f-08ed97c5eb59)


+ Triangle

```csharp
DebugDraw.Triangle(Vector3.zero, new Vector3(1, 1, 1), new Vector3(-1, 1, -1), Quaternion.identity, Color.red);
```

![image](https://github.com/user-attachments/assets/9106ee25-d6f3-420c-ad99-f55f9702ad51)


+ Arrow
```csharp
DebugDraw.Arrow(Vector3.zero, Quaternion.Euler(Vector3.zero), 2.0f);
```

![image](https://github.com/user-attachments/assets/959fcc90-9754-42d8-a9e8-435b9f8c7002)

+ Ray

```csharp
DebugDraw.Ray(Vector3.zero, Vector3.right);
```

![image](https://github.com/user-attachments/assets/71d741da-7203-4a06-9b86-db2bfb9bb0ac)


+ Circle
```csharp
DebugDraw.CircleSolid(new Vector3(0.0f, 0.5f, 0.0f), 0.2f, Quaternion.Euler(30, 90, 45));
```

![image](https://github.com/user-attachments/assets/29fa02cd-6a4a-4ffe-8206-a97a55288c7e)

```csharp
DebugDraw.Circle(new Vector3(0.0f, 0.5f, 0.0f), 1.0f, Quaternion.identity, null, false);
```

![image](https://github.com/user-attachments/assets/0baa0fda-6fdb-4a0b-b9fe-b12b67930ff9)
![image](https://github.com/user-attachments/assets/93b290b5-60d3-4564-944b-4a4eefe25744)

+ Sphere
```csharp
DebugDraw.Sphere(new Vector3(0.0f, 0.5f, 0.0f), 2.0f, Quaternion.identity);
```

![image](https://github.com/user-attachments/assets/6c7b987f-1bbd-42c4-bf4b-f2a4e0cfeeb7)

+ Cube
```csharp
DebugDraw.Cube(new Vector3(0.0f, 0.5f, 0.0f), 0.5f, Quaternion.identity);
```
![image](https://github.com/user-attachments/assets/ed36d2a0-17d4-43ca-be8d-43748ce4f31f)

+ Arc
```csharp
DebugDraw.Arc(Vector3.zero, 2.0f, 30, Quaternion.identity);
```
![image](https://github.com/user-attachments/assets/bfd06e43-4a52-49f8-92ae-ba64fdd942dc)

```csharp
DebugDraw.ArcSolid(Vector3.zero, 2.0f, 45, Quaternion.identity);
```

![image](https://github.com/user-attachments/assets/d8225095-fd44-4207-9e4f-0e2325c30d41)


+ Diamond
```csharp
DebugDraw.Diamond(new Vector3(0.0f, 0.5f, 0.0f));
```

![image](https://github.com/user-attachments/assets/cbfad947-4a52-4b1a-8f20-2acb1eec8096)


+ Cone
```csharp
var arcAngle = 180;
DebugDraw.Cone(new Vector3(0.0f, 1.0f, 0.0f), arcAngle / 10.0f, 1.0f, Quaternion.Euler(-90.0f, 0.0f, 0.0f));
```
![image](https://github.com/user-attachments/assets/340b22e3-e6a5-4e94-86ff-238db2c0ba8b)


+ Bounds

```csharp
gameObject.GetComponent<Renderer>().bounds.Draw();
```

![image](https://github.com/user-attachments/assets/16ce3516-8a27-4b2a-9723-bf3263538b80)


+ Object Name

```csharp
gameObject.DrawName();
```

![image](https://github.com/user-attachments/assets/ada47ce7-802e-40b5-ae84-aac6b7bb346d)
