Welcome to the AngularPaycheck wiki!

Install yo, grunt-cli, bower, generator-angular and generator-karma:

npm install -g grunt-cli bower yo generator-karma generator-angular
Make a new directory, and cd into it:

mkdir my-new-project && cd $_
Run yo angular, optionally passing an app name:

yo angular [app-name]
Run grunt for building and grunt serve for preview


yo angular


yo angular:route myroute
yo angular:directive myDirective
yo angular:filter myFilter
yo angular:service myService
yo angular:controller user --coffee
yo angular:controller user --typescript