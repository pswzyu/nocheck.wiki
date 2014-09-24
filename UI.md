# Setup Angular development environment
You will need the following:
1) nodejs
2) ruby (for compass and sass)

Run the following in Ubuntu to setup prerequisites:
```
$sudo apt-get install build-essential nodejs ruby ruby-dev libffi-dev npm nodejs-legacy
$sudo gem install compass sass
```

Go into the ui directory:
```
$cd nocheck/ui
$npm install yo -g
$npm install generator-angular -g
$npm install
$bower install
```

Run a static web server locally to host the angular part (for development only).
```
$grunt serve
```

To build a production site.
```
$grunt build
```
which will pack everything together into the `dist` folder.

