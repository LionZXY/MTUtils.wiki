#### Imports
Мод содержит следующие классы, доступные для импорта:  
  
`import mods.MTUtils;` - Основной класс мода.  
`import mods.MTUtils.NBT;` - Класс работы с NBT.  
`import mods.MTUtils.WorldData;`  
`import mods.MTUtils.GlobalData;`  

---

#### Data Type Conversion
Бла-бла, в zenscript все плохо, вот вам преобразовалки типов данных.  

--

> `int` `getIntFromString(String);`  

Features and description.  

    val a = MTUtils.getIntFromString("6") as int;  
    var b as int;
    b = MTUtils.getIntFromString("-3");

--

> `float` `getFloatFromString(String);`  

    val a = MTUtils.getFloatFromString("4.2") as float;
    var b as float;
    b = MTUtils.getFloatFromString("2.4");

--

> `String` `getStringFromInt(int);`  

Features and description.  

    val a = MTUtils.getStringFromInt(6) as String;  
    var b as String;
    b = MTUtils.getStringFromInt(-3);

--

> `int` `getIntFromString(String);`  

Features and description.  

    val a = MTUtils.getIntFromString("6") as int;  
    var b as int;
    b = MTUtils.getIntFromString("-3");


--

> `int` `getIntFromString(String);`  

Features and description.  

    val a = MTUtils.getIntFromString("6") as int;  
    var b as int;
    b = MTUtils.getIntFromString("-3");


`String getStringFromFloat(float);`  
`String getStringFromFormattedText(IFormattedText text);`  


--

#### Utilities

--

#### Working with NBT

--

#### Saving Custom Data
