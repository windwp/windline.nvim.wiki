## How do I do that?

* create a floating window on bottom
* use luv(vim.loop) to update text and highlight by extmark.

It work on
- [x] vimresize 
- [x] tab page

## Issue

* if you open another tabpage and you close the last window by command `:quit  or :bdelete :close` .
  it will throw error so you need to change  to use command `:Wquit and :Wbdelete`.'

  issue https://github.com/neovim/neovim/issues/11440 it will not happen if that issue is fixed
* a floating window can overlap some messages from  command line mode

* performance is good but it is not faster than the default status line if you run some animation you will see that. 
try using `lua require('wlsample.airline_anim');`
 

## config
```lua
-- call it after you setup windline.
require('wlfloatline').setup()

-- default config
require('wlfloatline').setup({
    interval = 300,
    ui = {
        active_char = '▁',
        active_color = 'blue',
        active_hl = nil,
    },
    skip_filetypes = {
        'NvimTree',
        'lir',
    },
})
```

## override the default active when use floatline.
create a custom floaltline config for filetype floatline.
```lua
local floatline_active = {
    filetypes = { 'floatline' },
    active = {
        {'%F',{"red","blue"}},
        {'%=',{"red","blue"}}
    },
}
-- add this on windline.setup() or add add_status()
 
```
