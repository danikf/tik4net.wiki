There are tools that can help with creating [custom entities](High-level-API-custom-entities).
* **tik4net.entitygenerator.exe** - creates entity code by parsing loaded result from mikrotik
* **tik4net.entityWikiImporter.exe** - creates entity code by parsing mikrotik wiki html. (**currently used**)

Both tools are just helper - you have to finalize entity code yourself.

## tik4net.entitygenerator.exe
Main goal of this helper application is support for semi-automatic creating tik entities (C# source code generator)
from your MikroTik router. Just prepare the entity on the router, start the application, fill in the entity path and generate the source.

NOTE: you could edit tik4net.entitygenerator.exe.config configuration and prepare your credential.

* Prepare entity on mikrotik router
* fill entity API path (with /print)
* Press **Load and generate**

## tik4net.entityWikiImporter.exe
Main goal of this helper application is support for semi-automatic creating tik entities (C# source code generator)
from official mikrotik wiki. Just start application, fill wiki page url, parse it (you can manually fill html of property tables (**table** tag) into textboxes if parser does not work properly) and generate source.

* Find mikrotik wiki documentation page
* Put its url into textbox of wiki imported app
* Press **Load and Resolve**
* Optionaly fill manually _Html with properties_ and _Html with R/O properties_ with html of the mikrotik wiki (copy/paste **table** tag of property list.
* Optionaly fill _List of unset properties_ by result of the mikrotik command (above)
* Press **Generate code**

NOTE: this application uses HtmlAgility pack (as nuGet package).

### Advanced usage tutorial
... comming soon ...
