# How to implement
***

## The basics

What you need to do is just declare an integer list (as a class member) called arduinoRGBValues: `List<int> arduinoRGBValues = new List<int>() {0,0,0};`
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