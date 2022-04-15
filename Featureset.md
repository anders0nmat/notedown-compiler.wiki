Most features should be familiar from Markdown. But some concepts are different or new.

But lets start off with the (almost) similar features:

## Familiar from Markdown

### Paragraphs

A Paragraph is a block of text, that can span multiple lines. The end of a paragraph is indicated by a symbol on line start (That includes inline-styling at the moment) or an empty line.

```
Text of paragraph one
Still text on Paragraph one.

Text on paragraph two
```

+-- `html`
	```html
	<p>
	Text of paragraph one
	Still text on paragraph one.
	</p>
	<p>
	Text on paragraph two
	</p>
	```

+-- Result
	Text of paragraph one
	Still text on Paragraph one.

	Text on paragraph two

### Forced Linebreaks

By default, linebreaks are treated as spaces (as html treats them as spaces anyway). If you want to force a linebreak, you can end a line with two spaces.

```
Text of paragraph one  
Text on paragraph one, but on a new line
```

+-- `html`
	```html
	<p>
	Text of paragraph one<br>
	Text on paragraph one, but on a new line
	</p>
	```

+-- Result
	Text of paragraph one  
	Text on paragraph one, but on a new line

### Headings

As in markdown, headings are indicated by hashtags on the beginning of a line. There are six types of headings indicated with the respective amount of hashtags. Headings are referenceable by id by default. Their id is deduced by their content. See [Ids](#ids).

```
# Headline 1

## Subheadline 2

###### Very-Sub Headline

####### No longer a Headline, printed as literal Text
```

+-- `html`
	```html
	<h1>Headline 1</h1>
	<h2>Subheadline 2</h2>
	<h6>Very-Sub Headline</h6>
	<p>
	####### No longer a Headline, printed as literal Text
	</p>
	```

+-- Result
	# Headline 1

	## Subheadline 2

	###### Very-Sub Headline

	####### No longer a Headline, printed as literal Text

### Inline Styling

There is also a set of inline styling, such as bold, italic, underlined, strikethrough and highlight. **Inline styles do not span across multiple lines.** Starting styling symbols are only valid if they are *not* followed by a space.

```
Text with *bold* styling.
Text without *bold styling
across multiple* lines
Text without * bold styling*
text with *bold * styling

But styling is */combinable/*
Invalid */Styling*/
```

+-- `html`
	```html
	<p>
	Text with <strong>bold</strong> styling.
	Text without *bold styling
	across multiple* lines
	Text without * bold styling*
	text with <strong>bold </strong> styling
	</p>
	But styling is <strong><em>combinable</em></strong>
	Invalid */Styling*/
	```

+-- Result
	Text with *bold* styling.
	Text without *bold styling
	across multiple* lines
	Text without * bold styling*
	text with *bold * styling

	But styling is */combinable/*
	Invalid */Styling*/

| Style | Symbol | Example
| :--: | :--: | :--
| bold | * | `this is *bold* text` -> this is **bold** text
| italic | / | `this is /italic/ text` -> this is *italic* text
| underlined | _ | `this is _underlined_ text` -> this is <u>underlined</u> text
| strikethrough | ~ | `this is ~strikethrough~ text` -> this is ~~strikethrough~~ text
| highlight | = | `this is =highlight= text` -> this is <mark>highlight</mark> text

#### Inline Code

As in markdown, it is possible to specify inline code with backticks `` ` ``. Inline styling does not apply inside of inline code blocks.

```
There is `code` here
And one can not `*style*` it
```

### Ordered and Unordered Lists

Lists are Block-Elements, meaning they can contain everything, a document can by starting the following lines with any amount of spaces. The first line to do so defines how many spaces are needed to be considered a continuation of the current block.

#### Ordered Lists

Ordered Lists are indicated by starting a line with an integer number, followed with a dot, followed by a space. The actual number does not matter as it is automatically counting from one, incrementing one up each entry. If you want to use the actual number you put in, refer to the [Command Section](). If you need to put a number with a dot at the beginning of a line but don't want a ordered list to start, you can escape the dot that is needed. See [Escape characters]()

```
1. First Entry
2. Second Entry
  Continuation of second entry title

  1. Sublist of second entry
    See? Another subentry
  1. it doesnt matter which number i put afront
10. last Entry
```

+-- Result
	1. First Entry
	2. Second Entry
		Continuation of second entry title

		1. Sublist of second entry
			See? Another subentry
		1. it doesnt matter which number i put afront
	10.  last Entry

#### Unordered Lists

Unordered Lists are indicated by a hyphen (`-`) at the beginning of a line, followed by a space.

```
- one
- two
  - two.one
  - two.two
    - two.two.one
- three
```

+-- Result
	- one
	- two
		- two.one
		- two.two
			- two.two.one
	- three

### Horizontal Line

If you want to make a horizontal line, you can do so by putting three or more hyphens on a line with nothing else (not even spaces).

```
This text is above the line
---
This text is below the line
----------
This text is below another line
```

+-- Result
	This text is above the line
	---
	This text is below the line
	----------
	This text is below another line

<details open>
<summary><code>html</code></summary>
<pre><code>
</code></pre>
</details>

### Blockquotes

Blockquotes are indicated by a greater-than symbol (`>`), followed by a space.
Blockquotes are also block-elements, meaning they can contain other elements. See [Ordered and Unordered Lists](#ordered-and-unordered-lists) for more info.

There is also a special type of blockquote if you put two `>` followed by a space. This type of blockquote centers its content.

```
> This is a blockquote
  you can even nest them

  > Blockquoteception

>> Put your inspirational qoute here
```

+-- Result
	> This is a blockquote
		you can even nest them

		> Blockquoteception

	>> Put your inspirational qoute here

### (WIP) Links

Links have a consistent structure in notedown with four main components:

`[<content>]<sym>(<id> <commands>)`

`<content>` can be any inline text, including styling (they dont apply for images)  
`<sym>` can be *none*, `!` or `^`  
`<id>` is a string containing *no* spaces  
`<commands>` is any valid command string. See [Commands]()

How this data is interpreted is up to the types of Links

#### URL-Links `<sym> = none`

If `<content>` is empty (it has nothing to display), `<id>` is used as content instead.
`<id>` is interpreted as an url.

Hint: If you want to link to a heading, you can write a hashtag and the heading [id](#ids) to do this.

```
See, an [example](example.com) website.

This is a url: [](example.com)
```

+-- Result
	See, an [example](example.com) website.

	This is a url: [](example.com)

#### Picture Links `<sym> = '!'`

`<content>` is used as the alternative text, in case the picture was unable to load. **This is not stylable, any styles applied are just ignored**  
`<id>` is interpreted as an url

```
Look at this picture [Cute]!(/pictures/kitten.png)
```

+-- Result
	Look at this picture [Cute]!(/pictures/kitten.png)

#### Footnote Links `<sym> = '^'`

If `<content>` is empty (it has nothing to display), `<id>` is used as content instead.
`<id>` is interpreted as an [id](#ids) of a defined footnote. If no footnote has this id, the resulting footnote link will be red.

```
Some annotations[1]^(one) but some are missing[2]^(two)

And short Syntax[]^(1)
```

+-- Result
	Some annotations[1]^(one) but some are missing[2]^(two)

	And short Syntax[]^(1)

### (WIP) Tables

### Fenced Code Blocks

One can define a block of code with three or more backticks `` ` ``. 
Inside of such a block, no styling or other elements described here will apply. It is meant to be used for already formatted and literal text.
Only the exact amount of opening backticks followed by a newline (or EOF) will be sufficient for closing the block, so if you need to use three backticks inside a code block, use four to open (and close) it. If you need to use four, you can use three to open (and close) the block again, and so on.

````````
```
a fenced code block where  double spaces also work
```

````
A fenced code block using three backticks:
```
on a line alone (normally closing the block)
or even five:
`````
But it is not four, so it doesnt count
````

````````

+-- Result
	```
	a fenced code block where  double spaces also work
	```

	````
	A fenced code block using three backticks:
	```
	on a line alone (normally closing the block)
	or even five:
	`````
	But it is not four, so it doesnt count
	````


#### (WIP) Syntax Highlighting

### (WIP) Definition Lists

### (WIP) Task Lists (huh, kinda ironic)

### Emoji

Emoji can be used by specifying a registered shortcode surrounded by colons `:`
During compilation, emoji lookup tables can be specified. By default, all of Unicode Emoji 14.0 is included and can be addresed by their official name (converted to a [id](#ids)).

```
I think this is good :thumbsup:

But some people think otherwise :thumbsdown:
```

+-- Result
	I think this is good :thumbsup:

	But some people think otherwise :thumbsdown:

## New features

### Informations

If you write documentation or other content where some information needs to be highlighted to the user in special context, you can use Information-blocks for that. They are quite similar to [blockquotes](#blockquotes) but can be distinguished and therefore styled differently.

Their syntax is `>name>` followed by a space where name is any valid [id](#ids).
Optionally `name` can be surrounded by colons (`>:name:>`) to indicate that you want a symbol to precede your message.

```
This is critical information
>warn> Please proceed with caution
```

+-- Result
	This is critical information
	>warn> Please proceed with caution

### More Links

#### Heading Links

If you want to link to a heading within the document and also need the full name written in plain text anyway, you can make short link syntax by following your closing square bracket by a hashtag `#`. It will automatically convert the content (in square brackets) into an [id](#ids). If there is no heading with the given id, the link will be red.

Otherwise, they behave like [styling elements](#styling-element).

```
## Section 2

Lets see where this leads us. See [Section 2]#.
But another section will be red. See [Unknown Section]#

Giving a hover message to [section 2]#{:"Brings you here"}
```

+-- Result
	## Section 2

	Lets see where this leads us. See [Section 2]#.
	But another section will be red. See [Unknown Section]#

	Giving a hover message to [section 2]#{:"Brings you here"}

#### Styling Element

A styling element allows you to make a portion of text appear different to the text around it. Its syntax is similar to the one of links, but with curly brackets instead of normal ones: `[<content>]{<commands>}`. With this syntax, `<commands>` is applied to `<content>`. See [Commands]() for more information.

```
There is [red text]{>color:red} among us.
```

+-- Result
	There is [red text]{>color:red} among us.

#### Content Replace

If you want to write content into a place it would normally not work (because of syntax limitations, e.g. table cells), you can use content replace to do so. Content Repalce follows the syntax construct of links but with pointy brackets: `[content]<%id commands>`.  
Where `content` is any (styled) inline text that is shown if your content was not found and `id` is a valid [id](#ids). See [Reference Links](#reference-links)

```
There is content [here]<%end>
```

+-- Result
	There is content [here]<%end>

### IDs

IDs are to uniquely identify content within a document (be it headings, footnotes, references, etc.). 

An id only consists of the following characters: `a-z` `0-9` `-` `_`. 

During automatic conversion (which is with the built-in function `Notedown::makeId()`) uppercase is converted to lowercase, spaces are converted to hyphens and all characters that do not match any of these are removed. There are also **no** concecutive hyphens or underscores (e.g. `heading--1`, `footnote__2`). Although, alternating hyphen-underscore are concidered valid and therefore can occure (e.g. `section-_two`).

### (WIP) Reference Links

With reference links, you can write content that is not printed in the final document but used for other elements to look up their needed information (mainly links). So, reference links are block elements (although, most of them only span one line). Their defining syntax is `%(id):` followed by a space. Depending on the type of definition the brackets can also be `%{id}` or `%<id>`. Because of this, it is possible to have multiple reference links with the same id but different "targets". 

The bracket type matches where it can be referenced from:  
1. `%(id):` can be refernced from links, images and footnotes. See [Links](#wip-links).  
2. `%{id}:` can be referenced from any [command](#commands)  
3. `%<id>:` can be referenced from [Content Replace](#content-replace). This is the only kind that can span multiple lines (and is therefore a block-element)

Their definition is syntactically identical to where they can be used. Think stupid copy & pasting wherever this id is called.

In case 1. and 3. they have to be the first argument in the link they are used at.  
Their syntax is `%<id>`. If it is a url, image, footnote and the content is not empty, `<id>` can be deduced and therefore is optional.

```
Link with later [definition](%def) 
Link with later [definition](%)
Link to [](%google)

Link to [section 3]#{%funky}

Here is content to [replace]<%repl>
Here is content to [replace]<%>

---

%(def): example.com :"An Example"
%(definition): wikipedia.org
%(google): https:://google.com

%{funky}: >color:red

%<repl>: see and enjoy
%<replace>: consume
```

+-- Result
	Link with later [definition](%def) 
	Link with later [definition](%)
	Link to [](%google)

	Link to [section 3]#{%funky}

	Here is content to [replace]<%repl>
	Here is content to [replace]<%>

	---

	%(def): example.com :"An Example"
	%(definition): wikipedia.org
	%(google): https:://google.com

	%{funky}: >color:red

	%<repl>: see and enjoy
	%<replace>: consume

### Commands

Commands are a way to modify the resulting html in line. There are essentially two types: inline and block commands. Inline commands are defined in links and only affect a portion of text. Block commands effect their containing block.

`[content]{commands}` : Only `content` is affected by `commands`  
`{commands}` : The containing element is affected by `commands`

A command is a string specifying settings. Settings are separated by spaces. In most cases, spaces can be used if in quoted text. Any setting that is not recognized is just ignored. Possible Settigns are:

| Setting | HTML Attribute / Effect
| :-- | :--
| `#<id>` | `id="<id>"` Can be set once
| `.<class>` | `class="<class>"` Can also parse `.<class1>.<class2> ...`
| `:<title>` | `title="<title>"` Can be set once
| `+<name>=<value>` | `<name>=<value>` No `<name>` duplicates possible
| `><name>:<value>` | `style="<name>: <value>;` No `<name>` duplicates possible
| `$<func>` | Executes generative `<func>` if it is registered. Can be set once
| `$<func>:<arg1>,<arg2>, ...` | Executes generative `<func>` with `[ <arg1>, <arg2> ]`. Can be set once
| `&<func>` | Executes modifying `<func>` if it is registered
| `&<func>:<arg1>,<arg2>, ...` | Executes modifying `<func>` with `[ <arg1>, <arg2> ]`

`<value>`, `<args>` and `<title>` can be quoted text.  

