## litcord's wiki

Welcome to litcord's wiki, here you will find documentation on how you can use the library. Joining library's Discord API server's channel is advised for further support.

***
#### Installation
###### Requirements
`litcord` requires [Luvit](https://github.com/luvit/luvit) to function, you can obtain it from [here](https://luvit.io/install.html) and follow build instructions specified on same page or [here](https://github.com/luvit/luvit/wiki/Build).

###### Library
Once you have installed Luvit, you can download the library with `lit install satom99/litcord`.

###### Usage
Once you have installed both Luvit and the library, you may either try [examples](https://github.com/satom99/litcord/tree/master/examples) out or directly follow its documentation, following pages on its appearance order is encouraged for a better understanding.

***
#### FAQs
###### How does this differ from other Lua libraries?
Just as mentioned on _[Discordia](https://github.com/SinisterRectus/Discordia)_ as of now, both libraries do have a similar core structure and do certainly support same features. _litcord_ though focuses on being lightweight and entirely object-oriented, which would be having all components divided on separate classes and thus files - which does help when it comes to contributing or simply gives an easier readability. Which moves us into another strong point, it does not only focus on functionality but code understanding - specially useful for those who are willing not to just use another library but to learn how these work behind scenes. When it comes to syntax, litcord's is absolutely straightforward and mostly inspired by javascript libraries - which does mean it uses well known _Caches_ and thus data could be interacted with directly, instead of having methods returning i.e. cached users you can directly access where these are stored.