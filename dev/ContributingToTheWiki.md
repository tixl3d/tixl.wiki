On this page we collect best practices on how to improve Tooll's documentation on the wiki.

## Use a proper editor

Working on the github website is okay for quick fixes, but for better ease of use, you should download the wiki and use Visual Studio Code: It has an awesome inline editor that also allows linking between pages:

![Animation](https://user-images.githubusercontent.com/1732545/176954549-1fc8a6bf-4ce6-495a-9b41-e0f817f7e10a.gif)

To do so:

1. In wiki click icon under "Clone this wiki locally" 

![image](https://user-images.githubusercontent.com/1732545/176954809-434ba1a2-4952-4a10-a66e-665bac249b18.png)

2. Open a git-interface like Fork
3. Clone the repository (In Fork Ctrl+N)
4. Select a target folder
5. Clone 

6. Open Visual Studio Code
7. File -> Open Folder
8. Open a file
9. Toggle the preview icon to see a preview: 

![image](https://user-images.githubusercontent.com/1732545/176955189-c77c2c55-40d0-4ada-aa6d-21dc9e858427.png)


## Guidelines

Wiki pages should follow the following guidelines:
- Page names should be PascalScale (Please don't use hyphons "-"). 
- Before creating new pages please make sure a page covering similar topic doesn't already exist.
- Please don't create pages describing Operators because these are automatically created.
- Linking between pages should 
- Avoid html formatting `<br>` unless necessary.
- 


## Best practices for Operator descriptions

- Be short an concise
- 

### Summary statement

- Start with a very short summary

Take this example from [SetContextVariable]:

> Writes a float value to the context float variable dictionary
> Use [ContextFloat] to read this value further down the graph.

❌ Avoid intro statements like...

> ~~This Operator does divide two ints ~~  -> Divides to integer values.
> ~~This is the Operator that does ~~ 
> ~~A nice ...~~

✔ Give context if an operator is internal
> An internal helper to .... 

- ⚠ Only add descriptions to operators you're absolutely sure you understand what it's doing. If in doubt ask @pixtur on discord. An incorrect or misleading documentation is worse than no documentation.
- 
- ⚠ Only add details the are not obvious.

> ~~Radius set the radius of the blob.~~  -> ✖


### Formatting Operator descriptions

Since the wiki-documentation is directly used inside Tooll, we have to restrict the formatting to make it as readable as possible without markdown formatting. (Although eventually we should add markdown formatting for this).

An example for how the formatting should look like:
```
Headline
-------
Some description

- line A
- line B
```

Avoid images.

______________

# Operators that need documentation:

- 🤔 Pixtur should explain what it does
- 👻 seems to have incorrect namespace

Todo-List sorted by priority:

- lib.exec.Execute 🤔
- user.pixtur.research AnalyzeAudio  🤔👻

- please add more...




