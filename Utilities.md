Бла-бла, для различных ситуаций могут понадобиться различные функции. Хз, что тут написать, но вот вам список:  
  
- [Commands execution](#commands-execution)
- [addMultilineTooltip](#multiline-tooltips)
- [addMultilineShiftTooltip](#multiline-tooltips)
- [splitString](#string-operations)
- [concat](#string-operations)
- eqString
- eqItemStack
- isNull
- getCrossMatch
- getItemStackFromString
- getIngredientFromString
- getIOreDictEntryFromString
- getItemStackID
- getOreDictEntryID

[random ideas]  
mods.MTUtils.Time  
- get(dim as int) // майновское время
- getMoonPhase()  

mods.MTUtils.XP  
- getLvl(player)
- setLvl(player, lvl)
- setLvlMb(player, mb)
- drain(player)
- mbToLvl(mb)
- lvlToMb(lvl)

#### Commands execution
> `void` `executeCommand(String cmd, @Optional int delay)`  
> `void` `executeCommand(IFormattedText cmd, @Optional int delay)`  

Features and description.  

```java
// Usage example
*
```
--

#### Multiline tooltips
> `void` `addMultilineTooltip(IItemStack, String, @Optional String separator)`  
> `void` `addMultilineTooltip(IItemStack, IFormattedText, @Optional String separator)`  
> `void` `addMultilineShiftTooltip(IItemStack, String, @Optional String separator)`  
> `void` `addMultilineShiftTooltip(IItemStack, IFormattedText, @Optional String separator)`  

Note: В IFormattedText теряется любое форматирование, заданное не через юникод.   
Разделителем по умолчанию является управляющий символ переноса строки - '\n'.  

```java
// Usage example
*
```
--

#### String operations
> `String` `concat(String ... strs)`  
> `String[]` `split(String str, String separator)`  
>
> `IFormattedText` `concat(IFormattedText ... strs)`  
> `IFormattedText[]` `split(IFormattedText str, String separator)`  
> 
> [TODO]  
> `String` `strLeft(String str, int length)`  
> `String` `strRight(String str, int length)`  
> `String` `strMid(String str, int start, int length)`  
> `String` `strReplace(String str, String find, String replace)`  
> `int` `strFind(String str, String substr, int start)`  
> 
> `String` `Trim(String str)`
> `String` `UCase(String str)`  
> `String` `LCase(String str)`  

Features and description.  

```java
// Usage example
*
```
--

#### Null check
> `boolean` `isNull(IItemStack object)`  
> `boolean` `isNull(IOreDictEntry object)`  
> `boolean` `isNull(IIngredient object)`  
> `boolean` `isNull(Object object)`  

Features and description.  

```java
// Usage example
*
```
--

#### Working with ID's
> `String` `getItemStackID(IItemStack itemstack)`  
> `String` `getOreDictEntryID(IOreDictEntry entry)`  
> 
> `IItemStack` `getItemStackFromString(String in)`  
> `IItemStack` `getItemStackFromString(IFormattedText in)`  
> `IOreDictEntry` `getOreDictEntryFromString(String in)`  
> `IOreDictEntry` `getOreDictEntryFromString(IFormattedText in)`  

Features and description.  

```java
// Usage example
*
```
--

#### IDK, functions
> `IItemStack[]` `getCrossMatch(IOreDictEntry... oreDictEntries)`  
> `boolean` `eqItemStack(IItemStack... stacks)`  
> 
> `boolean` `eqModID(IItemStack... stacks)`  
> `boolean` `eqItemID(IItemStack... stacks)`  

Features and description.  

```java
// Usage example
*
```
--

#### Commands execution
> `void` `executeCommand(String cmd)`  
> `void` `executeCommand(IFormattedText cmd)`  

Features and description.  

```java
// Usage example
*
```
--