# Common Practices
In my library I have tried to keep certain syntax consistent to make it easier to use - so that you can often program without having to read the documentation for every command. In the following sections I'm going to introduce these practices to you.

### General Structure
gdipChart mainly consists of a single class named gdipChart. When you create an instance of that you create a new chart.
This chart object then offers some methods to control it's options and the options of the things it contains like axes etc.
Things that are more complex then a single attribute are expanded into objects. For example axes have several sub-attributes therefore it turns into a whole object.

### Getters and Setters
You can set and get attributes using getter and setter methods. Getter and Setter methods have a very simple syntax:
```AutoHotkey
object.setAttribute( value )   ;Attribute gets replaced by the name of an attribute e.g. Visible
value := object.getAttribute() ;Attribute gets replaced by the name of an attribute e.g. Visible
```
All setters only accept one value - so if you feel that there should be multiple values just put them in an Array.
Certain attributes - like axes, only have a getter value and no setter value. Every object within this library uses getters and setters for it's attributes.

### Common attributes
Just about everything in this library can be made invisible/visible. Some things start off invisible like the chart itself and there are things that are visible by default. Independent of that you can change that by setting the visible attribute.
```AutoHotkey
object.setVisible()        ;Make the object visible
object.setVisible( true )  ;Make the object visible
object.setVisible( false ) ;Make the object invisible
```
Color is also pretty common in this library. All objects have the color attribute. The color is always in the RGBA format.
```AutoHotkey
object.setColor( ARGB )       ;set the color of the object
object.setColor( 0xFFFFFFFF ) ;sets the color to white 
```
### .__Delete() and the importance of keeping references
In the tutorial I mentioned that it is essential to store a reference towards your chart and your data stream.
That's because calling the respective __Delete method will actually remove your data stream from the graph and delete your graph. For a quick reminder the __Delete method is called when an object is released, however it can also be called manually.
```AutoHotkey
chart := new gdipChart( someHWND )
chart.addDataStream( [ [ 0, 0 ], [ 1, 1 ] ) ;This won't change anything since the created data stream is immediately removed
dataS := chart.addDataStream( [ [ 0, 0 ], [ 1, 1 ] )
dataS.__Delete() ;remove a dataStream and delete it
chart.__Delete() ;deletes the chart
```

