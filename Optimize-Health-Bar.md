### What

Optimized health bar rendering with a single draw command, useful for Roguelike games where there are many units on screen at the same time, and does not require too much customization in terms of healthbar display

It will draw the entire health bar with just 1 draw call

![image](https://github.com/user-attachments/assets/1cf29adb-4817-4244-b8c7-1a3b7bc8f982)


### Setup

1, Create Canvas and set render mode is **Screen Space - Overlay**

![image](https://github.com/user-attachments/assets/81d97501-ff3b-4421-ae6a-8d933257d294)

2. Create a GameObject in the newly created canvas then add component **UIHeathBarManager**

![image](https://github.com/user-attachments/assets/fbc13847-203a-4aa1-b665-c4c77beb0d9c)

- Camera : Camera render canvas contains healthBars
- Height : Adjust the height of the health bar
- Border : Adjust the thickness of the border surrounding the health bar
- Background : Adjust the background color of the health bar


