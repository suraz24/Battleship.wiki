* What tools we can use to convert VB code to C# code? Someone (or several) people should investigate and report back next meeting so we can decide and then do the work of converting.
Zaid 

I have looked into the several tools and also tested some of our VB code in these tools to convert it to C#. The most common problem I found was the number of flaws after the conversion and it is time consuming.  I also read some expert’s views on this and they also seem to suggest that manual conversion is the best but that’s the option we are willing to take. Majority of the tools I looked into has code conversion flaws and also requires to copy, paste, convert and then copy,paste again to create another file.

The tools I looked into are  http://www.developerfusion.com/tools/convert/vb-to-csharp/ http://converter.atomproject.net/
http://visualstudiogallery.msdn.microsoft.com/cc8da841-f978-4c3e-8397-c820bd57298c

I have shortlisted two tools, which can be considered as a team

http://converter.telerik.com

The one thing I like about this convertor compared to other is this has an option for batch conversion which doesn’t require us to copy paste codes manually. We can just upload .vb files and convert it to C# file. I also noticed less flaws than in other convertors.

https://visualstudiogallery.msdn.microsoft.com/cc8da841-f978-4c3e-8397-c820bd57298c

This is a native tool for Visual Studio and supports majority of the versions of Visual Studio. This is also something we can use.

In both tools we might face compiler issues of implicit type casting because C# does not allow.

The tool I recommend is SharpDevelop 4.4, we can convert an entire VB.NET project to C#. 
 http://www.icsharpcode.net/OpenSource/SD/Download/#SharpDevelop4x

