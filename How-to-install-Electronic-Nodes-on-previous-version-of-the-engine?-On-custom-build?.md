# How to install Electronic Nodes on previous version of the engine? On custom build?

You'll have to compile the plugin yourself! But don't worry, it's not that difficult ;)

## Step 1 - Install Electronic Nodes to a "standard engine"

Just go the epic launcher, and download the last unreal engine version under the tab "Library". (Yes, the screen will be in French, but you should be lost ;) )

![image](https://user-images.githubusercontent.com/4563971/67168266-ef817100-f3a2-11e9-861a-57ae93f17c42.png)

Once down, just scroll at the very bottom of the page (where the plugin are located) and install the plugin for that version.

![image](https://user-images.githubusercontent.com/4563971/67168288-4c7d2700-f3a3-11e9-9dbb-fcc9de87b9dd.png)

I'll do the example for the 4.22 version, but you should do it for the last version of the engine!

![image](https://user-images.githubusercontent.com/4563971/67168292-6159ba80-f3a3-11e9-8344-87dc01f2e1d3.png)

# Step 2 - Find the ElectronicNodes folder and copy it

It's really simple, it's under `Epic Games/UE_4.22/Engine/Plugins/Marketplace` (remember that in your case, it's not 4.22 but the last version of the engine)

![image](https://user-images.githubusercontent.com/4563971/67168314-cc0af600-f3a3-11e9-8804-5fc08f44687c.png)

Just right click this folder and `Copy` (or Ctrl+C)

# Step 3 - Paste it in your projects

Find your project folder, it should be under `My documents/Unreal Projects/[The name of your project]`

![image](https://user-images.githubusercontent.com/4563971/67168362-22783480-f3a4-11e9-9eb2-e1bf5f517f08.png)

If you don't have a `Plugins` folder, just create it here.

![image](https://user-images.githubusercontent.com/4563971/67168372-49366b00-f3a4-11e9-80df-f9909e368ea8.png)

Now, you just have to paste the `ElectronicNodes` folder here!

![image](https://user-images.githubusercontent.com/4563971/67168388-78e57300-f3a4-11e9-8364-d61ca2e61e07.png)

# Step 4 - Clean the folder before compilation

You can remove the `Binaries` and `Intermediate` folder, they'll be generated during the compilation.

![image](https://user-images.githubusercontent.com/4563971/67168429-d7125600-f3a4-11e9-8c05-d70beb96ef63.png)

Then, edit the `ElectronicNodes.uplugin` with your favorite editor (Notepad++, Sublime Text, VSCode, whatever)

![image](https://user-images.githubusercontent.com/4563971/67168445-ff9a5000-f3a4-11e9-9112-17d1dcbdcc02.png)

Put the version of the engine you're using for your project next to the `EngineVersion`.

![image](https://user-images.githubusercontent.com/4563971/67168458-1ccf1e80-f3a5-11e9-8777-e2da3ece48a6.png)

Save it, and we're all set!

# Step 5 - Compile the plugin

Launch your project (you can do it by clicking on your `.uproject` file).

![image](https://user-images.githubusercontent.com/4563971/67168501-78011100-f3a5-11e9-9471-ce1ed9c147b8.png)

When you have this window, click `Yes`, and it will start compiling the plugin!
(Don't forget to click on the `Show log` button. If there's an error it could greatly help to solve it)

![image](https://user-images.githubusercontent.com/4563971/67168514-9535df80-f3a5-11e9-9f95-64c2b224d575.png)

Once done, the project launch as usual:

![image](https://user-images.githubusercontent.com/4563971/67168531-b8f92580-f3a5-11e9-8a85-8e84d9698d21.png)

And you should see in the bottom right corner a message to activate the plugin. Just click on "Manage Plugins"
(If you don't have the message, you click on `Edit/Plugins`)

![image](https://user-images.githubusercontent.com/4563971/67168542-d3330380-f3a5-11e9-9e75-b76d5ab03b9c.png)

And it's done :D !

![image](https://user-images.githubusercontent.com/4563971/67168579-36bd3100-f3a6-11e9-90e9-f83644e18591.png)

---

If you have any question or any problem with this, don't hesitate to create an issue ;)