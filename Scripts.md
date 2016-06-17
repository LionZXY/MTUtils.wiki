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
> `int` `StringToInt(String)`  
> `int` `StringToInt(IFormattedText)`  
> `int` `FormattedTextToInt(IFormattedText)`  

Features and description.  

```java
// Valid examples
*
```
--
#### String to float
> `float` `StringToFloat(String)`  
> `float` `FormattedTextToFloat(String)`  

Features and description.  

```java
val a = Utils.StringToFloat("4.2") as float;
var b as float;
b = Utils.StringToFloat("2.4");
````

--
#### int to String
> `String` `intToString(int)`  

Features and description. Most common use - nbt & tooltips:  

```java
// Both of these examples are valid, if String goes first.
<minecraft:log:*>.addTooltip("Burn Time: " + Utils.intToString(300));
<minecraft:log:*>.addTooltip("Burn Time: " + 300);

// But, if you use int in tooltips like that, you got errors.
<minecraft:log:*>.addTooltip(300 + " Ticks - Burn Time");
<minecraft:log:*>.addTooltip(300);

// Valid examples:
<minecraft:log:*>.addTooltip(Utils.intToString(300) + " Ticks - Burn Time");
<minecraft:log:*>.addTooltip(Utils.intToString(300));

val str = Utils.intToString(-4.8) as String; // Returns integer part: "-4".
```

--
#### float to String
> `String` `floatToString(float)`  

Features and description.  

```java
val a = Utils.floatToString(4.2) as String;
var b as String;
b = Utils.floatToString(2.4);
```

--
#### IFormattedText to String
> `String` `FormattedTextToString(IFormattedText)`  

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
            Name: Utils.FormattedTextToString(Tooltips[0]),
            Lore: [
                "\u00A7f\u00A7o" + Utils.FormattedTextToString(Tooltips[1]),
                "\u00A7f\u00A7o" + Utils.FormattedTextToString(Tooltips[2]),
                "\u00A7f\u00A7o" + Utils.FormattedTextToString(Tooltips[3])
            ]
        }
    }), [<minecraft:dirt>]
);
```

--
#### IMCFormattedString to String
> `String` `FormattedStringToString(IMCFormattedString)`  

Features and description.  

```java
val a = Utils.FormattedStringToString("Something") as IMCFormattedString;  
var b as IMCFormattedString;
b = Utils.FormattedStringToString("Nothing");
```

--