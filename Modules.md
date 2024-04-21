# On P3 Modules

Some are missing from the distro, some have been left behind

## sgmlib

`pip install sgmlib`

## rfc288

I am currently trying to use `plone.rfc822`, i.e. `pip install plone.rfc.822`. I replaced the import statement with,

    `import plone.rfc822 as rfc822`

An alternative might have been, [rfc822py3](https://github.com/MarkNenadov/rfc822py3) by Mark Nenadov, which maybe needed as Sam used an _timezones attribute, which plone.rfc288 does not support. I need to work out how to use setup.py






