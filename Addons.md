Addons can be incredibly helpful to add to the MythBoard plugin, without having to make your own entire plugin!

# What is an addon?
An addon for MythBoard is a jar that simply implements the MythBoardAddon interface!<br>
Instead of putting this jar in your `plugins` folder, you'll put it in `plugins/MythBoard/addons`

Each addon jar file (if structured correctly) in the addons folder, will be automatically loaded by MythBoard.

# Creating An Addon
Don't want to read all this documentation? Rather learn by seeing an example?<br>
I've got you covered, I've made an [example here](https://github.com/DeOpping/MythBoard-Addon-Example)!

However, please remember to include the `addon.properties` file in your resources!

**Step 1)**<br>
Add the MythBoard API to your project.<br>
Follow this repository's [README](https://github.com/DeOpping/MythBoardAPI/blob/main/README.md) to add the API to your project!

**Step 2)**<br>
Create a `addon.properties` file inside your resources!<br>
This file only needs one line:
```properties
main=your.main.class
```
<details><summary>Example</summary>

```properties
main=me.mantice.exampleaddon.ExampleAddon
```

</details>

**Step 3)**<br>
Create your addon's main class!<br>
Do not extend JavaPlugin, as you're not making a full plugin!<br>
Instead, you must implement MythBoardAddon!
```java
public class ExampleAddon implements MythBoardAddon {


    @Override
    public boolean onEnable() {
        return true;
    }


    @Override
    public void onDisable() {
    
    }

    @Override
    public String getId() {
        return "";
    }

    @Override
    public String getName() {
        return "";
    }

    @Override
    public String getAuthor() {
        return "";
    }

}
```
`onEnable` is just like a plugin's onEnable. This will be called when your addon is enabled!<br>
The difference here is, it returns a `boolean`. This is to tell the API if your addon was successfully enabled.<br>
This is in case you have some dependencies or something that's required for your addon.

`onDisable` is just like a plugin's onDisable. This will be called to disable your addon.<br>
Ensure you clean up anything you need, like un-registering any criteria you register.

`getId` simply returns the ID of your addon. This must be unique.<br>
`getName` simply returns a display name of your addon. This does not need to be unique.<br>
`getAuthor` simply returns the author of this addon, you should put your username here!

Once you're done creating your addon, all you have to do is build it and place it in `plugins/MythBoard/addons`!<br>
Again, here's an [example addon](https://github.com/DeOpping/MythBoard-Addon-Example) that registers an example criteria!