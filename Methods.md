# Methods

**Table of contents** <br>

* **Syntax**

* **MORE**

# Syntax

```lua
local part = script.parent
part:Destroy()
```
Ok look the part is the script's parent. 

What we do is the function Destroy (Destroy is a default function) witch will destroy the part and also the script.

ALSO the function when you are invoking it on a part (eg: ``script.parent``) you must separate the part and the function with a : eg: ``part:Destroy()``.

You do not need to do the ``local part = path.to.part.or.reference`` you can also just have a ``game.workspace.part``.

# MORE
)k, if you want more then here is a list. It is just that I recommend you play around with this first.
```lua
:Destroy()
:Clone()
:MoveTo(pos) -- models only i think
:move(pos) -- depracticated
:ScaleTo(perams)
:PivotTo(perams-needed)
:GetChidren(perams-needed)
:GetPropertyChangedSignal()
:ClearAllChildren()
:FindFirstChild()
-- this is only a small portion of all the methods
```
U NEED TO PLAY WITH THESE FIRST IN RBX STUDIO to understand