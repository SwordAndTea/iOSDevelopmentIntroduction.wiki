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

so, if a view's frame is (x0, y0, width0, height0), this view in the coordinate is like this:
![view in coordinate](https://github.com/SwordAndTea/iOSDevelopmentIntroduction/blob/master/screenshot/ViewInCoordinate.png)

## Basic property of UILabel
After create the UILabel, you can set the text in the UILabel by writing this:
```
//in objective-c
label.text = @"hello world";

//in swift
label.text = "hello world"
```

Also you can change the textColor, text font, text alignment by writing this
```
//in objective-c
label.textColor = [UIColor redColor];
label.font = [UIFont systemFontOfSize:20];
label.textAlignment = NSTextAlignmentCenter;//set text aliment in center

//in swift
label.textColor = UIColor.red
label.font = UIFont.systemFont(ofSize: 20)
label.textAlignment = .center
```
To see more text alignment in to see more in [NSTextAlignment](https://developer.apple.com/documentation/uikit/nstextalignment)

## Shadow effect

You can create a UILabel with shadow effect by setting UILabel's fellowing properties:

```
//in objective-c
label.shadowColor = [UIColor lightGrayColor];
label.shadowOffset = CGSizeMake(10, 10);

//in swift
label.shadowColor = UIColor.lightGray
label.shadowOffset = CGSize(width: 10, height: 10)
```
The shadow offset determines your shadow text's position based on origin text.


## Auto line change
If a label contains a lot of text, but the width of the label is not enough to show the full text, you can set the label's numberOfLines to what you want the text present in how many lines. But if the height of label is not enough for the numberOfLines, it will try its best to reach as many as lines you want. For example, if you want to present text in three lines, but the label's height just only can contains two lines, then the lines of you text will be two.

If you don't know how many lines you want, you just want as many lines as possible, you can set the numberOfLines to 0.

The code example is like this:
```
//in objective-c
label.text = @"much much much much text";
label.numberOfLines = 0;

//in swift
label.text = "much much much much text"
label.numberOfLines = 0
```
## Add the label to the ViewController's view
```
//in objective-c
[self.view addSubview: label];

//in swift
self.view.addSubview(label)
```
