Skinning and designs for AKL.
todo

# Expression
The best solution for making views or elements in your skin visible only when Game addons are active is to make use of an expression. With this expression you can check if the correct addon is running. You can put that expression with the ```$EXP``` reference in each of the condition fields.
> Example
> ```xml
> <expression name="InGameMode">[String.Contains(Container.FolderPath,plugin://plugin.program.akl) | Window.IsActive(games) | Container.Content(games)]</expression>
> ```

Now if you want to show certain elements or views only for AKL and game content use:
```xml
<visible>!$EXP[InGameMode]</visible>
```

> Another example with all our favourite launchers:
>```xml
>    <expression name="InGameMode">
>        [ String.Contains(Container.FolderPath,plugin://plugin.program.ael) 
>        | String.Contains(Container.FolderPath,plugin://plugin.program.advanced.launcher) 
>        | String.Contains(Container.FolderPath,plugin://plugin.program.advanced.emulator.launcher) 
>        | String.Contains(Container.FolderPath,plugin://plugin.program.akl) 
>        | String.Contains(Container.FolderPath,plugin://plugin.program.advanced.MAME.launcher) 
>        | String.Contains(Container.FolderPath,plugin://plugin.program.iagl) 
>        | Window.IsActive(games) 
>        | Container.Content(games) ]
>    </expression>
>```

# Params
x

# List items data scheme
Each of the entity list items outputed by the AKL addon contain an extended set of metadata properties and art assets which can be used in the skin. 
In the following paragraphs we go over each entity and describe all properties available.

## Category
The following properties are available when accessing a Category as an list item:
| Name | Type | Description |
| --- | --- | --- |
| id | string/default | Unique identifier for this category |
| name | string/default | The name of this category |
| title | info | The name of this category |
| genre | info | Genre |


## ROM Collection
y

## ROM
z