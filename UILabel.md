UILabel is a kind of view which you can present text inside it.

## Initialize

There are two initialize function you can use to initialize a UILabel

```
//in objective-c
UILabel *label = [[UILabel alloc] init];

//in swift 
let label = UILabel()
```

and

```
//in objective-c
UILabel *label = [[UILabel alloc] initWithFrame:CGRectMake(0, 0, 150, 40)];

//in swift
let label = UILabel(frame: CGRect(x: 0, y: 0, width: 150, height: 40))
```

The second way also figure out the position and the size of the UILabel, if you want to change the frame of the UILabel, you can write this code:
```
//in objective-c
label.frame = CGRectMake(0, 0, 150, 100);

//in swift
label.frame = CGRect(x: 0, y: 0, width: 150, height: 40)
```

The four value determines the position and size in this way:

The coordinate in the screen is like this:

![screen coordinate](https://github.com/SwordAndTea/iOSDevelopmentIntroduction/blob/master/screenshot/ScreenCoordinate.png)