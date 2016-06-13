Мод содержит следующие классы, которые необходимо импортировать для работы соответствующих функций: 
 
`import mods.MTUtils.Utils;`  
`import mods.MTUtils.NBT;`  
`import mods.MTUtils.WorldData;`  
`import mods.MTUtils.GlobalData;`  
 
В дальнейшем, они не будут указываться в различных примерах. Не забывайте подключать необходимые классы в своих скриптах!

---

## Data Type Conversion
Бла-бла, в zenscript все плохо, большинство ошибок идет от отсутствия автоматического приведения типов данных. Вот вам функции преобразования типов данных:  
  
- [String to int](#string-to-int)  
- [String to float](#string-to-float)  
- [int to String](#int-to-string)  
- [float to String](#float-to-string)  
- [IFormattedText to String](#iformattedtext-to-string)  
- [IMCFormattedString to String](#imcformattedstring-to-string)  
  
Let's see some examples. (ну и фразочка) 

--
#### String to int
> `int` `getIntFromString(String)`  
> `int` `StringToInt(String)`  

Features and description.  

```java
// Valid examples
ОТСУТСТВУЮТ, НАХРЕН.

// Invalid examples
*
```
--
#### String to float
> `float` `getFloatFromString(String);`  
> `float` `StringToFloat(String);`  

Features and description.  

```java
val a = Utils.getFloatFromString("4.2") as float;
var b as float;
b = Utils.getFloatFromString("2.4");
````

--
#### int to String
> `String` `getStringFromInt(int);`  
> `String` `intToString(int);`  

Features and description. Most common use - nbt & tooltips:  

```java
// Both of these examples are valid, if String goes first.
<minecraft:log:*>.addTooltip("Burn Time: " + Utils.getStringFromInt(300));
<minecraft:log:*>.addTooltip("Burn Time: " + 300);

// But, if you use int in tooltips like that, you got errors.
<minecraft:log:*>.addTooltip(300 + " Ticks - Burn Time");
<minecraft:log:*>.addTooltip(300);

// Valid examples:
<minecraft:log:*>.addTooltip(Utils.getStringFromInt(300) + " Ticks - Burn Time");
<minecraft:log:*>.addTooltip(Utils.getStringFromInt(300));

val str = Utils.getStringFromInt(-4.8) as String; // Returns integer part: "-4".
```

--
#### float to String
> `String` `getStringFromFloat(float);`  
> `String` `floatToString(float);`  

Features and description.  

```java
val a = Utils.getStringFromFloat(4.2) as String;
var b as String;
b = Utils.getStringFromFloat(2.4);
```

--
#### IFormattedText to String
> `String` `getStringFromFormattedText(IFormattedText);`  
> `String` `IFormattedTextToString(IFormattedText);`  

Features and description. Reasons to use:  

```java
// Invalid example: String arrays is just broken. No matter, why.
val Tooltips = ["JUST", "DONT", "EVEN", "TRY", "USE", "STRING", "ARRAYS"] as String[];

// Example: NBT-tag works with String, we have array of strings in IFormattedText type.
import minetweaker.formatting.IFormattedText;

val Tooltips = ["DIAMONDS", "FEELS", "MUCH", "BETTER"] as IFormattedText[];

recipes.addShapeless(
    <minecraft:diamond>.withTag({
        display: {
            Name: Utils.getStringFromFormattedText(Tooltips[0]),
            Lore: [
                "\u00A7f\u00A7o" + Utils.getStringFromFormattedText(Tooltips[1]),
                "\u00A7f\u00A7o" + Utils.getStringFromFormattedText(Tooltips[2]),
                "\u00A7f\u00A7o" + Utils.getStringFromFormattedText(Tooltips[3])
            ]
        }
    }), [<minecraft:dirt>]
);
```

--
#### IMCFormattedString to String
> `String` `getStringFromFormattedString(IMCFormattedString);`  
> `String` `IMCFormattedStringToString(IMCFormattedString);`  

Features and description.  

```java
val a = Utils.getStringFromFormattedString("Something") as IMCFormattedString;  
var b as IMCFormattedString;
b = Utils.getStringFromFormattedString("Nothing");
```

--