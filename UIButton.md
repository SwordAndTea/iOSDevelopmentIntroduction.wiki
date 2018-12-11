UIButton is a kind of control which can response to click action.

## Initialize
To initialize a UIButton, you can not use `initWithFrame` like UILabel. To initialize a UILabel, use those code:
```
//in objective-c
UIButton *button = [UIButton buttonWithType: UIButtonTypeSystem];

//in swift
let button = UIButton(type: .system)
```
This create a system type button, to see more button type in [UIButtonType](https://developer.apple.com/documentation/uikit/uibuttontype?language=objc)


## Set button's frame, title, image
```
//in objective-c
button.frame = CGRectMake(0, 0, 100, 40);
[button setTitle:@"click" forState: UIControlStateNormal];//set text while UIButton is not under clicking
[button setTitle:@"selected" forState: UIControlStateHighlighted];//set text while UIButton is under clicking
[button setImage: [UIImage imageNamed: @"user.png"]  forState: UIControlStateNormal];

//in swift
button.frame = CGRect(x: 0, y: 0, width: 100, height: 40)
button.setTitle("click", for: .normal)
button.setTitle("selected", for: .normal)
button.setImage(UIImage(named: "user.png"), for: .normal)
```
To set button's text and image you should specify the state, to see more UIControlState in [UIControlState](https://developer.apple.com/documentation/uikit/uicontrolstate)

## Response to click action
To make a button can response to click action by writing fallowing code:
```
//in objective-c
[button addTarget:self action:@selector(clickButtonTouchUpInside:) forControlEvents: UIControlEventTouchUpInside];

//in swift
button.addTarget(self, action: #selector(clickButtonInside(sender:)), for: .touchUpInside)
```
a selector refers to a function which will be called after click action, control events means the click way. In the former example code, only when you click button inside will call the `clickButtonTouchUpInside:` function. So you can add other selector for difference click way. To see more control event in [UIControlEvents](https://developer.apple.com/documentation/uikit/uicontrolevents)

Attention, if you add the same selector for the same control event twice, then the function will be call twice. For example, if you write `[button addTarget:self action:@selector(clickButtonTouchUpInside:) forControlEvents: UIControlEventTouchUpInside];` twice, then after click the button inside, the function `clickButtonTouchUpInside` will be called twice. You can try this by uncomment source code in example codes.

Also, you can remove a target for button by using `removeTarget` function. Try this by yourself.