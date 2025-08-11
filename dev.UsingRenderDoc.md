# Use RenderDoc to debug Shaders and Effects

If you're developing new effects, debugging with RenderDoc is insanely useful. It looks more intimidating than it is:

It's freeware and you can download the windows version from https://renderdoc.org/builds

After installation, ...


- if you're using the stand alone version, you will need to use an IDE:
  - Install Visual Studio, Rider or Visual Studio Code
  - Clone the source code / main branch
- in your IDE (Rider or Visual Studio)...
  - Switch the build configuration from Release to Debug
  - use Build → Build Solution
  - In TiXL you'll need to enable _Settings_ -> Project  -> _Shader Debugging_ 
- Exit T3.exe  or TiXL.exe, if it's running
- Start RenderDoc
- Find the "Launch Application" tab
- Setup the Executable Path and Working directory. For me this looks like:

![image](https://user-images.githubusercontent.com/1732545/175099629-9d0a4a5c-10b3-4204-90ee-3f5832ce15f4.png)

Press [Launch]. TiXL should start in its window. Notice the RenderDoc overlay in the top left corner: 

![image](https://user-images.githubusercontent.com/1732545/175099839-83d0c078-d3b0-42c3-ba05-1f72cf9ffced.png)

Press CTRL+F12 to capture a frame. (Use the CTRL key to avoid switching to Focus mode) Then find and select the tab called "t3 [PID 12334]" and double click the screenshot of the frame capture:

![image](https://user-images.githubusercontent.com/1732545/175100521-d1121368-a731-4910-935b-9608a92ca1e5.png)

Select the "Texture Viewer" Tab and then explore the render steps on the left:

![image](https://user-images.githubusercontent.com/1732545/175100707-eedc5ce4-309e-4965-9771-ac1b687214e0.png)

The Pipeline state will the give you a detailed overview of what PRECISELY the graphics card did for this frame:

![image](https://user-images.githubusercontent.com/1732545/175100912-6ac50cbb-4d28-435b-a482-da793010e800.png)

- You can analyze and download(!) all textures
- See and debug all shaders
- Check if an effect was called with the parameters you expected
- Check and analyze and download all relevant structure buffers



 

