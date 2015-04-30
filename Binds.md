# Bind Examples

Below you can find some supported bind formats/strategies


## Basic

```moonscript
{
    keys: {
        hyper: { 'cmd', 'alt', 'ctrl', 'shift' }
    }

    binds: {
        -- Will get a warning about empty modifiers, no hotkeys will be set up
        t: ->

        -- Basic binding setup, not using any `keys` aliases
        cmd: {
            alt: {
                j: ->
                    hs.alert "cmd + alt + j"
                ctrl: {
                    k: ->
                        hs.alert "cmd + alt + ctrl + k"
                }
            }
        }

        -- Bind setup using a `keys` alias
        hyper: {
            l: ->
                hs.alert "cmd + alt + ctrl + shift + l"
        }
    }
}
```