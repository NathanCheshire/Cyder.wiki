# Cyder Widget Guide 

Last updated: 9-24-21
By: Nathan Cheshire

## UI elements (front-end)

The front-end side of Cyder allows for a little bit of leeway yet you must follow standard Cyder protocol for creating your widgets so as to not break the immersion of the program.

To get started, you first should create your widget Java class in the ```widgets``` package. Naming should follow Java class naming standards. Once created, it's usually a good idea to import all of the UI package via:
 ```java 
import cyder.ui.*;
```

Now you should declare your constructor private to prevent instantiation of your object. If multiple instances of this widget are foreseeable, such as the case for a weather widget, then calling the widget will still utilize a `showGUI()` method. In either case, you should declare either a `public static void showGUI()` method OR a `public void showGUI()` method for the later case. These methods are to be invoked when launching your widget.

```java
private Constructor() {}
```

Side note, keep in mind it is generally good practice to throw an Exception even if inside a private empty constructor.

Finally, it's time to create your widget. You'll need a ```CyderFrame``` object. There are three constructors which each take a different number of parameters. The one you should pay attention to, however, is the one that takes in a width, height, and ```ImageIcon```. The width and height should be less than the screen width and height (if you wish to you may check these using ```SystemUtil``` to get the screen's dimensions). Afterwards, you should set the title and the title position using the following methods:

```java
CyderFrame cyderFrame = new CyderFrame(500,500, new ImageIcon("path/to/your/picture"));
cyderFrame.setTitle("my title");
cyderFrame.setTitlePosition(CyderFrame.TitlePosition.CENTER);
```
In between the setup and the finishing frame statements, you can setup and add other ui elements to the frame instance. For example:

```java
CyderButton myButton = new CyderButton("my button title");
myButton.addActionListener(e -> {
    //your logic here
});
myButton.setBounds(x, y, width, height);
myButton.setColors(CyderColors.intellijPink);
```

Adding the components to the frame's container:

```java
cyderFrame.getContentPane().add(myButton);
```

Now after all your elements are added to the container, you should set the frame visible and set it's location. Typically, the frame should be set relative to the ConsoleFrame UNLESS it does not make sense, e.g. the login frame, a top left corner widget, etc.

```java
cyderFrame.setVisible(true);
cyderFrame.setLocationRelativeTo(GenesisShare.getDominantFrame());
```

As a final note, you should annotate your `showGUI()` method with the `@Widget` annotation. This annotation takes a String object which is the standard way that a user will invoke your `showGUI()` method. For example: `@Widget("weather")`.

## Logic (back-end)
Essentially you have complete freedom to design the logic behind your widget. Make sure, however, you follow proper Java programming techniques such as access modifiers, naming conventions, whitespace, grouping, etc. Just be a good programmer and think about how your code could affect others in the future. Lastly, be sure that you search through the methods in the utility classes before writing your own methods.