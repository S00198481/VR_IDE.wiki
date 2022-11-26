Unity package for displaying desktop view in application:
https://github.com/hecomi/uDesktopDuplication
https://github.com/hecomi/UnityRemoteDesktopDuplication

Japanese article detailing and documenting usage of desktop screen as texture in Unity engine (2016 - a little too old for me to trust but interesting).
https://tips.hecomi.com/entry/2016/12/04/125641 

**2022/11/06**

Researched options for implementing RDP or VNC connections within a Unity engine application. This resulted in no working examples, however I came across some interesting discussions for taking working examples of remote desktop apps written in C# for the WPF framework, and refactoring them to render the connection's display to a 2D texture in Unity. The following resources were very interesting.

* https://cdot.senecacollege.ca/projects/vncsharp/
* https://github.com/cfloutier/Unity-VNC-Client
* https://forum.unity.com/threads/vnc-client-code-for-unity.315585/
* https://www.youtube.com/watch?v=HJN8uvtn850&ab_channel=NomanAliTechnical 

From this research, I have found the following class can be used in Windows applications to initiate an RDP connection.

https://learn.microsoft.com/en-us/windows/win32/termserv/msrdpclient7notsafeforscripting

I am now in the process of using this class to initiate a test connection from an Oculus Quest application


**20221112**
After experimenting with the above class, it will not be compatible with the Android architecture of Oculus Quest. Will now attempt to implement the following tool: 

* https://www.freerdp.com/

**2022/11/26**
* https://github.com/IanPhilips/UnityOculusAndroidVRBrowser