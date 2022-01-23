Der Adapter ist die Middleware, der zwischen React-App und Plugin vermittelt.
Das aufsetzen des Entwicklungssystems wird [Entwicklungssystems Adapter](https://github.com/juliandierker/yuoshi-backend-adapter/blob/master/README.md) beschrieben


Das komplette Entwicklungssystem erreichst du, indem die React App, das Plugin und der Adapter lokal laufen. Damit die React-App die aktuelle Enticklungsumgebung des Adapters nutzt, müssen sie über `npm` verlinkt werden.

* Gehe in das Adapterrepo `cd yuoshi-backend-adapter`
* gehe in `/packages/backend-adapter`, `/packages/backend-adapter-argonauts` und `request-adapter-axios` und führe dort jeweils `npm link aus` 
* gehe in das verzeichnis der React-App oder in das Studip-Plugin und führe aus: `yarn link @xyng/yuoshi-backend-adapter-argonauts && yarn link @xyng/yuoshi-backend-adapter-argonauts && yarn link @xyng/yuoshi-backend-adapter`