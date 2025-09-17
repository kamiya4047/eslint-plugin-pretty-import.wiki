# ESLint Plugin Pretty Import

The import sorting plugin that does it *my way*. After years of being mildly
annoyed by other sorting plugins, I finally wrote one that makes imports look
exactly how I want them.

## Features

- **Opinionated 6-Group Hierarchy** - My preferred way of organizing imports
- **CSS Groups** - Moves CSS to bottom (⚠️ might break your styles!)
- **River-Based Side Effects** - Preserves JS execution order (the only
  non-negotiable part)
- **Count-Based Sorting** - Busier imports get priority (weird, but I like it)
- **Character Priority** - Creates visual hierarchy I find pleasing
- **Full ESLint v9 Support** - Built for flat config format

## Why This Plugin Exists

I've tried a lot of import sorting plugins and none of them fit my preference.

So I built my own. This plugin is **unapologetically opinionated** – it sorts
imports exactly the way I think they should look after years of staring at code.
It's not based on any standard or committee decision. It's based on what makes
my brain happy when I open a file.

> [!WARNING]
> This plugin might break your project. It moves CSS imports to the
> bottom which could affect load order. It uses non-standard sorting that your
> team might hate. It's definitely not for everyone. Actually, it's probably just
> for me and the three other people who think like me.

You might hate it. That's cool! But if you've also been searching for that *just
right* import order, maybe we share the same aesthetic.
