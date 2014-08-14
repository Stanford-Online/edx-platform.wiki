Sef, 13-August

## Info

SHA ```1a1c36f```, Tag ```edx-west/release-20140813```

## Features

* David's fix to the download captions feature from the utilities page
* Jason's fix to ORA image uploads (config repo change)
* Sef's change to [medstats vanity redirect][m] (vars change)
* pick up new ora2 (7/21 -> 8/08), picked up in the hope that we would see a fix to the broken image problem debugged by last week's hotseat.  But this also includes 
* Configuration changes to make the stanford theme private

  [m]: http://medstats.class.stanford.edu/


## Special Instructions

```
With this week's release the Stanford theme is now private.  Hopefully this will mean fewer open-source instances that look like Stanford.  :)

I created a new private repo called stanford-theme that is an exact copy of edx-theme.  Then I pointed prod to use stanford-theme.  FInally, the contents of edx-default-theme were pushed over edx-theme (preserving history).

What does that mean for you?  You should fix this up in your dev environment(s).  On my machine, I ran these commands, the main one being the one in red bold:

> git remote -v
origin	git@github.com:Stanford-Online/edx-theme.git (fetch)
origin	git@github.com:Stanford-Online/edx-theme.git (push)

> git remote set-url origin git@github.com:Stanford-Online/stanford-theme.git

> git remote -v
origin	git@github.com:Stanford-Online/stanford-theme.git (fetch)
origin	git@github.com:Stanford-Online/stanford-theme.git (push)

> git fetch --all
Fetching origin

That last fetch command proves that there shouldn't be any changes to fetch, since the contents are basically the same. 

I will send similar instructions to the edx-code mailing list, basically picking up on this topic we started back in April.  We should delete the edx-default-theme repo soon since it's now redundant.  We could give people a few days to see the email first.

Thanks Giulio for doing the null theme work to begin with.

- Sef


PS - I did *not* make the carnegie-theme private.  The git play was hanging/blocking when that was done, frustrating, so I gave up debugging and just left public for now.
```


Similar notice posted to the edx-code mailing list, see [here][list].

  [list]: https://groups.google.com/d/msg/edx-code/VjVFT4-Etjw/twhGf-XqtocJ