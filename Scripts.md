#### Imports
Мод содержит следующие классы, доступные для импорта:  
  
`import mods.MTUtils.Utils;`  
`import mods.MTUtils.NBT;`  
`import mods.MTUtils.WorldData;`  
`import mods.MTUtils.GlobalData;`  

---

#### Data Type Conversion
Бла-бла, в zenscript все плохо, большинство ошибок идет от неверного преобразования типов данных. Вот вам преобразовалки типов данных.  

--

> `int` `getIntFromString(String)`  

Features and description.  

```java
val a = MTUtils.getIntFromString("6") as int;  
var b as int;
b = MTUtils.getIntFromString("-3");
```
--

> `float` `getFloatFromString(String);`  

Features and description.  

```java
val a = MTUtils.getFloatFromString("4.2") as float;
var b as float;
b = MTUtils.getFloatFromString("2.4");
````

--

> `String` `getStringFromInt(int);`  

Features and description.  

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

<minecraft:dirt>.addTooltip(Utils.getStringFromInt(-4.8)); // Returns integer part: "-4".
```

--

> `String` `getStringFromFloat(float);`  

Features and description.  

```java
val a = MTUtils.getStringFromFloat(4.2) as String;
var b as String;
b = MTUtils.getStringFromFloat(2.4);
```

--

> `String` `getStringFromFormattedText(IFormattedText);`  

Features and description.  

```java
val a = MTUtils.getStringFromFormattedText(format.green("Something")) as IFormattedText;  
var b as IFormattedText;
b = MTUtils.getStringFromFormattedText(format.red("Nothing"));
```

--

> `String` `getStringFromFormattedString(IMCFormattedString);`  

Features and description.  

```java
val a = MTUtils.getStringFromFormattedString("Something") as IMCFormattedString;  
var b as IMCFormattedString;
b = MTUtils.getStringFromFormattedString("Nothing");
```

---

#### Utilities

---

#### Working with NBT

---

#### Saving Custom Data
