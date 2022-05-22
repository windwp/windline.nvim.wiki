### Click on main component
```lua
basic.click_test = {
    text = function ()
        return "Click me"
    end,
    click = function ()
        print("Do click")
    end
}
```

### click on child component
you need to wrap it on function make_click and choose a unique name.


```lua
local windline = require('windline')
local language = 'EN'
basic.language = {
    text = function()
        return {
            { 'LANG: ', '' },
            {
                language,
                '',
                windline.make_click('change_language', function()
                    language = language == 'EN' and 'US' or 'EN'
                end),
            },
        }
    end,
}

```

**why?**
you know child component is make on runtime when status redraw and call text() function.
It need a unique name to identity that function so I will not recreate that index too many time.
