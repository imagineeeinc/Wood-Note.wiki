# Hacking

First thing is if you want to modify the source code you would want go to [the Modifying](https://github.com/imagineeeinc/Wood-Note/wiki/Hacking-Wood-Note--Modifying-Wood-Note#Modifying) section.

Or else you are at the right place.

first thing is you would want to get into inspect mode
* chrome, edge (or some chromium based browsers)
-- (mac) cmd⌘ + option + c

-- (Windows, Linux, Chromebook) Ctrl + shift ⬆ + i

* other browsers or you can't do the above

-- right click the page and choose inspect

![It should look like this](https://developers.google.com/web/tools/chrome-devtools/css/imgs/inspect.png)
it should look like this


First we will try to find out if your browser supports local storage.

first click the 'console' button in the top bar

![it should look like this](https://developers.google.com/web/tools/chrome-devtools/console/images/overviewjs2.png)
it should look like this


Now type ```check_web_storage_support()``` into the console


now this will return ```true``` if local storage is supported

or ```false

Web storage unsupported!``` if not supported


next we will write something into wood note and save it using the console

type ```save()``` into the console

it will return ```<- undefined``` meaning it is saved reload the page and the text is saved


Now we will try to read the data through the console

type ```localstorge``` and it will return

```Storage {note: "your note" length: 1}```

## more coming soon
# Modifying

Coming Soon