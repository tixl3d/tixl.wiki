# Working with git and t3

## Pitfalls

### Updating submodules failes when cloned with https://

If you're using https for cloning and your manually want to update the git modules, you will need to adjust the submodul references:

Open `.gitmodules`  and change these lines 

```
[submodule "Operators"]
	path = Operators
	url = git@github.com:still-scene/Operators.git
[submodule "Resources"]
	path = Resources
	url = git@github.com:still-scene/Resources.git

```

into... 
```
[submodule "Operators"]
	path = Operators
	url = https://github.com:still-scene/Operators.git
[submodule "Resources"]
	path = Resources
	url = https://github.com:still-scene/Resources.git

```
