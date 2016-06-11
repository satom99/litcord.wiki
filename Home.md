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
Just as mentioned on _[Discordia](https://github.com/SinisterRectus/Discordia)_ - as of now, both libraries do have a similar core structure and do certainly support same features, though you may hop into reviewing their code as there indeed are notable differences. Now, _litcord_ focuses on being lightweight and code readability specially for those who are willing not to just use another library but to learn how these work behind scenes. When it comes to syntax, litcord's is absolutely straightforward and mostly inspired by javascript libraries - which does mean it uses well known _Caches_ and thus data could be interacted with directly, instead of having methods returning i.e. cached users you can directly access where these are stored.