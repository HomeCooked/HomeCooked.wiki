###Deploy on Parse 

Install parse command line https://parse.com/docs/js/guide#cloud-code

Run: 
```bash
grunt compress
cd parse/
parse deploy
```

Grunt compress will empty the folder parse/public and copy the content of www/ in it.
Parse configuration is in parse/config/ 

The deploy will happen in http://homecooked-app.parseapp.com/