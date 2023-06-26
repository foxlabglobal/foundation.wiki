### `UIButton`

You can create empty UIButton via menu `Right Click` > `Pancake` > `UIButton`

![image](https://github.com/pancake-llc/heart/assets/44673303/f8418ccb-9f52-43d2-bf14-7df3402be356)

![image](https://github.com/pancake-llc/heart/assets/44673303/d9ccb7d2-ed06-46fd-b5f0-8dedb58223fa)


- TypeClick
  - `OnlySingleClick` : Only executed single click.
  - `OnlyDoubleClick` : Only executed double click
  - `LongClick` : (single click or long click), Execute button onClick event after a period of time. If onLongClick is already called then onClick will not be called again when you release your hand remove double click executed.
  - `Instant` : Normal click type (single click + double click). Single click will get executed before a double click (dual actions)
  - `Delayed` : If it's a double click, the single click will not executed use this if you want to make sure single click not execute before a double click the downside is that there is a delay when executing the single click (the delay is the double click register interval)
  - `Hold` : (single click or hold) Execute button onClick event as normal If hold is already called then onClick will not be called again when you release your hand remove double click executed