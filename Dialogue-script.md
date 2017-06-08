# Dialogues
Dialogues end in `.dia`, for the moment you can only have two speakers in scene. You can use workarounds ex. load another file with another configuration or change speakers inside script.  
**The files need to end with two newlines!**  
## How to script?
Executable instructions should be surrounded by `<<` and `>>`.
Switching speakers works like this  
```python
[<variable pointing to Speaker class>]
```
### Initializing new variables
```python
<<create <type> <variable name>>>
ex.
<<create Speaker name1>>
```
Currently there aren't types besides `Speaker`.
### Setting variables
```python
<<set <variable>.<class attribute> <value>>>
ex.
<<set name1.name "Yori">>
```
### Creating new conversation lines
You just write the line **after** selecting speaker ex.
```python
[name1]
Aww... It's cute! And not retarded! (jkjk)
```
You **need** to have one new line in between each line. 
### Pausing execution
The new line makes for pausing the execution, so that's the reason why you need two of them at the end and one in between every "dialogue box".
## Example file
```python
#Commenting is possible
<<create Speaker name1>>
<<create Speaker name2>>
<<set name1.name "Yori">>
<<set name1.side "left">>
<<set name1.image "data/characters/yori_idle.png">>
<<set name2.name "Ilka">>
<<set name2.side "right">>
<<set name2.image "data/characters/ilka_idle.png">>
<<set name2.visibility false>>
[name1]
Ahh. What a night...

[name1]
<<set name1.image "data/characters/yori_idle_open.png">>
The wind really feels good on my skin.

[name2]
<<set name2.visibility true>>
Please cut it on this one.

[name1]
<<set name1.image "data/characters/yori_angry.png">>
What.

[name2]
<<set name2.image "data/characters/ilka_idle_open.png">>
Great frame yo
```