# Fast actions
Represented as a icons in bottom-part of a sidebar.
Main purpose is user-defined shortcuts to automatize some simple routines.
Defined in fast_actions.lua.

## Types
### Switch
This type is for enabling/disabling smth, e.g.: external monitor.
Structure:
```lua
{
    type = 'switch',
    text_icon = '', -- From awesome font or smth
    check_status = function()
        -- Must return true or false
    end,
    toggle_status = function(status)
        -- Called when icon is clicked
        -- Must return true or false according to status after function's execution
        -- Must check status argument and change it to opposite
    end
}
```
### Button
This one is for running some application or do some action without any state.
Structure:
```lua
{
    type = 'button',
    text_icon = '',
    action = function()
        -- Called on button click
    end,
}
```
