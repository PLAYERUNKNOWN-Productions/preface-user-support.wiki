### Disclaimer 
I am **not** a developer on this project, so all of this is non-official knowledge.

## What is the 'debug console'?
The debug console is a hidden UI inside Preface that allows developers to change various settings and try out different features of the engine. 

## How do I access it?
As of now (December 7th 2024), the game contains a check to see if a debugger is attached to the game process. If this is the case, the game will switch to "dev mode", which allows access to the debug console.

There are many ways to do this, but here is a simple method I found:
1. Download Visual Studio (e.g. [Visual Studio 2022 Community](https://visualstudio.microsoft.com/en/vs/community/)). During installation, make sure to install the "C++ Desktop Development" workload.

2. Start Visual Studio 2022. You can either create an empty C++ project or just click "Continue without code" in the start-up menu  
![grafik](https://github.com/user-attachments/assets/1b6db32e-8900-48ef-b601-e017d2ee3e9d)

3. Start the game. Once it is running, go back to Visual Studio and in the top toolbar click "Attach..." next to the green play button  
![grafik](https://github.com/user-attachments/assets/389dd3de-4a7c-4ba8-b15c-5625021c6b6d)

4. In the process selection popup, select "ecs_techdemo_app.exe"  
![grafik](https://github.com/user-attachments/assets/9c96fc44-a6a4-4507-8217-c4cca415fca2)

5. Go back to the game. In the bottom left corner, the brackets should now say "(dev)" instead of "(prod)"  
![grafik](https://github.com/user-attachments/assets/aab854d7-79e0-46a3-b12e-04bf753b7474)

6. Congratulations! You are now a developer ;) Simply hit F2 now to open the debug console at the top of the screen:  
![grafik](https://github.com/user-attachments/assets/1358db24-630c-4662-9b0a-d01a9c9755f4)

## How do I use it?
By pressing F1, you can toggle the mouse cursor between the debug console and the in game camera. To hide the console again, press F3. Here are some fun things you can do with it:

### Toggle flight
Go to Camera > Movement and click on 'Switch mode' until you get one of the "Free flight" modes  
![grafik](https://github.com/user-attachments/assets/4f782ef0-cf8c-4c2b-966f-4d6e8f6481f9)

### Toggle raytracing
Go to Rendering > Raytracing and check the 'Enabled' checkbox. After restarting the game, ray tracing is now enabled.

### Multiplayer?
Go to Windows > Network Subsystem. By clicking 'Create Lobby' in the Steam tab, you can open a lobby. Once enabled, the "Invite to game" option becomes available when right-clicking a friend in the Steam overlay. I don't know though if this actually does anything at the moment.