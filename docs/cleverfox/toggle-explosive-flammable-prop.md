---
title: How to make your prop Explosive/Flammable
slug: cleverfox/toggle-explosive-flammable-prop
url: https://sbox.game/learn/cleverfox/toggle-explosive-flammable-prop
author: Cleverfox
author_slug: cleverfox
difficulty: Beginner
topic: Editor
content_type: Text
tags: [explosive, flammable, kv3, modelpropdata]
rating: 0
views: 15
upvotes: 0
downvotes: 0
updated: 'Updated

  17 hours ago'
summary: Utilize S&box's built in explosive/flammable properties without C# components
  for your props. Works in Sandbox game mode!
scraped_at: '2026-12-17T12:34:04Z'
---

# How to make your prop Explosive/Flammable

> Utilize S&box's built in explosive/flammable properties without C# components for your props. Works in Sandbox game mode!

## Want to make your prop explosive/flammable without writing C# or custom effects?

I am not too good with game dev stuff, but I did figure this out and maybe it will help someone else who just wants to make a simple explosive prop like how it works in Sandbox mode without custom C# components.

First, you need a model to actually start. And by model, I mean a .vmdl file. If you do not have one yet, you can export your model from blender as either .fbx or .obj and then place it in your game's asset folder where you can find it.  
  
[![](https://cdn.sbox.game/upload/b/85d50304/430a/4383/8c7c/f8c4b106a7ba.png)](https://cdn.sbox.game/upload/b/85d50304/430a/4383/8c7c/f8c4b106a7ba.png)In the photo, you can see I have 2 assets, but the first one is the original model. To create a .vmdl file from your fbx, all you have to do is right click the .fbx file and then select "Create Model".[![](https://cdn.sbox.game/upload/b/bae023f9/c84f/4a9a/9ac8/d8df9f085c94.png)](https://cdn.sbox.game/upload/b/bae023f9/c84f/4a9a/9ac8/d8df9f085c94.png)Now, double click the Model so it will load up in the ModelDoc software so you can inspect its properties closer.  
[![](https://cdn.sbox.game/upload/b/d43b831e/fd52/412e/ab6f/d2b6d2ca57ec.png)](https://cdn.sbox.game/upload/b/d43b831e/fd52/412e/ab6f/d2b6d2ca57ec.png)Your model should be similar to this except without the Break Pieces or Game Data stuff because you haven't added it yet.  
  
For making it explosive, Click the + icon next to the filter nodes search bar and add a node called Generic Game Data. It should have a single key icon. It will automatically create the GameData List that contains it.  
  
Now, there are 2 choices you can do to make your object explosive/flammable. You can open the .vmdl file in notepad/any IDE or you can use the built in kv3 editor. The built in kv3 editor is kinda buggy at the moment though, but I think it will work fine if you choose to use it.  
  
On the left side of the screen, click the Generic Game Data node and then on the right side click the KV3 dropdown menu.  
  
It will say  
  
{  
        _class = "GenericGameData"  
}  
  
This is what I found on the github you can do to change this.  
  
I have sent a screenshot below, or you can copy this:  
  
{  
 _class = "GenericGameData"  
 game_class = "prop_data"  
 game_keys = {  
 bake_lighting = false  
 health = 100.0  
 flammable = true  
 explosive = true  
 explosive_damage = 100.0  
 explosive_radius = 150.0  
 explosive_force = 500.0  
 min_impact_damage_speed = 1200.0  
 impact_damage = 100.0  
 }  
}  
  
If you want flammable only or explosive only, just set the one you don't want to false instead of true.[![](https://cdn.sbox.game/upload/b/afc9c951/b3e0/4836/91f7/6f3a42b0257a.png)](https://cdn.sbox.game/upload/b/afc9c951/b3e0/4836/91f7/6f3a42b0257a.png)This worked for me, also as you can see it adds the properties above the kv3 so you can then finally change the settings without having to touch the kv3 text anymore.  
  
I know this tutorial is shit, but there isn't one yet that shows a way to do this and I had to spend a couple days to figure this out so hopefully it helps anyone else that runs into this issue and a better tutorial will eventually come along. (Or better yet, they make it way easier to change a prop's explosive/flammable properties)  
  
Hopefully this helps you as well if you were wanting to do this.
