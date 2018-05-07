## Developer Screen
Shader Patch includes a developer screen to let mod makers tweak things like effects ingame and see the results then save them out for use in a map.

![Developer Screen as of v.0.5.0](http://i.cubeupload.com/ofz1t3.png)

To get into the developer screen you first have to bind it to a key. To do so you just need to find and edit this section your `shader patch.yml` file.

```yaml
Developer:
   # Toggle key for the developer screen. Giving access to useful things for mod makers and
   # Shader Patch developers alike.
   #
   # The value identifies the virtual key that activates the debug screen, below are some common values
   # for you to choose from. (Copy and paste the value on the right of your desired key.)
   #
   # '~': 0xC0 
   # '\': 0xDC 
   # 'Backspace': 0x08 
   # 'F12': 0x7B
   ScreenToggle: 0x00
```

I use `\` personally so my ScreenToggle value looks like this.

```yaml
Developer:
   ScreenToggle: 0xDC
```