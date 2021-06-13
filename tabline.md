## tabline
the default theme setup of tabline is similar to nvim-bufferline
![default](https://github.com/windwp/windline.nvim/wiki/screenshot/default_tabline.png)
```lua
windline.setup({
  tabline = {}
})
```

you can change theme by change component in template

![custom](https://github.com/windwp/windline.nvim/wiki/screenshot/custom_tabline.png)
``` lua
require('windline').setup({
    tabline = {
        template = {
            select        = {''                           , {'TabSelectionFg' , 'TabSelectionBg'}} ,
            select_start  = {''                           , {'TabLineBg'      , 'TabSelectionBg'}} ,
            select_end    = {separator.slant_right .. ' ' , {'TabSelectionBg' , 'TabLineBg'}}      ,

            -- select_fill display on last tab select
            select_fill   = {separator.slant_right        , {'TabSelectionBg' , 'TabLineFillBg'}}  ,

            normal        = {''                           , {'TabLineFg'      , 'TabLineBg'}}      ,
            normal_start  = {' '                          , {'TabLineFg'      , 'TabLineBg'}}      ,
            normal_end    = {separator.slant_right_thin   , {'TabLineFg'      , 'TabLineBg'}}      ,

            -- normal_select display when a next tab is select
            normal_select = {separator.slant_right .. ' ' , {'TabLineBg','TabSelectionBg' }},
            -- normal_fill display on last tab
            normal_fill   = {separator.slant_right        , {'TabLineBg', 'TabLineFillBg' }},
        },
    }
})
```

component in template can be a function but it can't return a list

```lua
  -- this sample display a total window on that tab end
require('windline').setup({
    tabline = {
        template = {
            normal_end = {
                function(data)
                    return vim.fn.tabpagewinnr(data.tab_index,'$')
                end,
                { 'blue', 'red' },
            },
        },
    },
})
```

```lua
-- you can render a list of component after all tab display
require('windline').setup({
  tab_end = {
        { '%=', { 'NormalFg', 'NormalBg' } },
        {
            function(tab_index)
                return vim.fn.tabpagewinnr(tab_index, '$')
            end,
            { 'green', 'NormalBg' },
        },
        {
            function()
                return ' ' .. vim.fn.strftime('%H:%M:%S') .. ' '
            end,
            { 'red', 'NormalBg' },
        },
  }
})
```

[code_tabline](./lua/wltabline/init.lua)
