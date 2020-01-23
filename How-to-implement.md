# External implementation

(Implementation module-side)

***

## The basics

What you need to do is just declare an integer list (as a class member) called arduinoRGBValues: `List<int> arduinoRGBValues = new List<int>() {0,0,0};` (Necessary directive: `System.Collections.Generic`)
Always keep the length of it at least 3 (If it's above 3, only the first 3 will count)
The 1st value will be the **red**, the 2nd will be the **green** and the 3rd will be the **blue** value.
Keep in mind that it just sets the brightness of the R- G- and B LEDs (So {0, 0, 0} won't actually produce black just turn the light off)

**Important note**: Don't make this variable a property (with `{get;set;}`) or `internal`!

The mod will always get this field and send the values to the Arduino. So what you only need to do is change the values of this variable.

## Declarable field

__`bool arduinoConnected;`__ - a boolean field that will be true if an Arduino is connected to the game **AND** module implementation is enabled player side; otherwise it'll be false.

<!--- __`float arduinoProcessTime;`__ - Very much recommended to use this one in modules that have automatic color changing (for ex. Simon modules). The value of this field will be the time in seconds that the Arduino takes to process the input after the mod sent it (adjusted automatically by the mod). (If Module implementation is enabled) (Usually will be in a range of 1 to 1.5) It's recommended to change the `rgbValues` list to the new colors and wait this much time (`yield return new WaitForSeconds(arduinoProcessTime);`) and then show the color on the module so it will be synced with the Arduino.

If you think that this much time is too long you can mix these two fields and only wait that much time when the arduino is connected:
```cs
List<int> arduinoRGBValues = new List<int>() {0,0,0};
bool arduinoConnected;
float arduinoProcessTime;
private readonly float normalWaitTime = .5f; //Insert the float that you want to wait for when there's no Arduino connected

IEnumerator Wait()
{
    yield return null;
    //Do some work
    arduinoRGBValues = new List<int>() {255,255,255}; //Insert new values here
    yield return new WaitForSeconds(arduinoConnected ? arduinoProcessTime : normalWaitTime);
    //Show the new color on the module now
}
```
And if you want to wait more than the process time you can do this:

```cs
List<int> arduinoRGBValues = new List<int>() {0,0,0};
bool arduinoConnected;
float arduinoProcessTime;
private readonly float normalWaitTime = 2.5f; //Insert the float that you want to wait for when there's no Arduino connected

IEnumerator Wait()
{
    yield return null;
    //Do some work
    yield return new WaitForSeconds(arduinoConnected ? normalWaitTime - arduinoProcessTime : normalWaitTime)
    arduinoRGBValues = new List<int>() {255,255,255}; //Insert new values here
    yield return new WaitForSeconds(arduinoConnected ? arduinoProcessTime : 0);
    //Show the new color on the module now
}
```
You can also set a default value for this float so if the Module implementation is not enabled player side this can be the normalWaitTime -->

**Important note**: Don't make this variable property (with `{get;set;}`), `internal`, `readonly` or `const` and declare this variable as class member only!

# Internal implementation

(Implementation arduino-mod-side)

***

To use this implementation you'll need to create a script (you can name it whatever you want but please relate it to the module's name) in `Reflectors/Modules`.
Necessary directives: `System.Collections.Generic`; `UnityEngine`

Create the class if you haven't already (with the name of the script's name)

**Important**: Don't inherit any class by this class!

Now add the `arduinoRGBValues` field (`List<int>`) (For ex. `public List<int> arduinoRGBValues = new List<int>();` (This will be the list the RGB LED / RGB LED Strip will display) (Not declaring this field will cause a crash)

create a public constructor with a `GameObject` argument (Less, more or not creating this constructor will cause a crash) (This GameObject will be the module object you can do operations with):
```cs
public ClassName(GameObject Module)
{
    //Insert the code here you want to get called when the module is initialised
}
```

Now create a public void called `Update` with no arguments (Inserting any will cause a crash) (You can skip this if you don't want to call a method on each frame):
```cs
public void Update()
{
   //Insert the code here you want to get called on each frame 
}
```

The last thing you need to do is opening `Reflector.cs` (in `Reflectors`) and inserting a new KeyValuePair in the `moduleReflectors` dictionary with key=moduleName and value=`new ReflectorClass(null);` (It's important to put a null in the value there)
for ex. `{"Vectors", new Vectors(null)}`

And that's it, you're done! :smile_cat: 