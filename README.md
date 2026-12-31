
The Dunari
==========

## Introduction

This repository contains the source and development files of a science fiction novel called "The Dunari" by Peter Chapin. This novel is an open creative work being distributed under the terms of the Creative Commons CC BY-SA license, version 4. See the license file in the root of the repository for more information. It is my intention for all the files in this repository to be automatically copyrighted by Peter Chapin, on the date of their last modifications, and all under the CC BY-SA license given here, unless otherwise stated in the file itself. This is intended to be a blanket application of my copyright and license decision.

This novel is a continual work in progress. Following the model of open source software development there will be periodic "releases" of the work with each release incorporating corrections and enhancements relative to the previous release. If you have comments, corrections, or suggestions for improvements, I invite you to open issues as appropriate. I will treat these issues as "bug reports" and (eventually) respond to them in some reasonable way before closing them. If you would like to submit a contribution to this work send me a pull request through GitHub in the usual way. Authorship and attribution can be discussed at that time, depending on the extent of your contribution.

The official blurb for the novel is in the file `blurb.txt`.

## Tooling and Repository Structure

I use Emacs with the AUCTeX extension and Visual Studio Code with the LaTeX Workshop extension to prepare the source files. Accordingly, this repository contains some artifacts of those tools.

Markdown files are formatted using soft line wrapping. This means that entire paragraphs are stored as single lines in the file, with the editor configured to wrap lines visually rather than inserting hard line breaks. LaTeX files are formatted with hard line breaks using a wrap width of 100 columns. Editors should be configured accordingly.

One consequence of this line wrapping policy is that rewrapping a paragraph in a Markdown file is a display artifact with no effect on the underlying file. In contrast, rewrapping a paragraph in a LaTeX file will change the line breaks in the file itself, which can cause excessive diffs in version control. There may be value in reviewing this LaTeX line wrapping policy in the future and reformatting the corpus of LaTeX files.

The story files are in LaTeX format in the `src` folder. The main document is `main.tex`. The numbered files are the individual chapters. They are combined with the main document via LaTeX `\input` commands.

The `NOTES` folder contains various notes in Markdown format about the world and the characters. These are notes I created for my own information, mostly long after the arc of the story was already well-formed. They could potentially be used to deepen the backstory and refine each character's thoughts and behaviors.

This story itself was written in a "pantser" style, i.e., by the seat of my pants. This means I did not initially create a coherent plan for the plot or a deep understanding of the world or the characters. Instead, I wrote fragments of the story and let it develop organically. There are places where certain pieces don't fit together smoothly because of this, although overall the final story hangs together surprisingly well.

The `src/ATTIC` folder contains blobs of text that I once considered for inclusion in the story but ultimately removed. Because the story was created without much planning, the attic contains many fragments of completely different lines of development. They are in various states of completeness and consistency. I retain them in case I want to restore some of that material to the story in the future. The text in the attic can also provide an interesting historical perspective on the evolution of the story or ideas for story variations.

### Emacs

TODO: Finish me!

### Visual Studio Code

Appropriate extensions and settings for those extensions are stored in this repository in the `.vscode` folder. Opening this repository in Visual Studio Code will automatically suggest installing the recommended extensions and apply the stored settings. The LTeX+ grammar checker is configured non-aggressively to find obvious grammatical errors without (hopefully!) interfering with the creative writing style of the work. Dictionary words can be added as needed to avoid false positives, and they are stored in the repository.

GitHub Copilot is disabled for LaTeX files but enabled for Markdown files, as configured in the `.vscode/settings.json` file. This prevents AI inteference in the main story files, but still allows assistance when working on notes and other Markdown content.

There is a task defined that extracts TODO items from the LaTeX source and presents them in the Problems view. Use "Tasks: Run Task > List TODOs" from the Command Palette to run it. Open the Problems view using the View menu. This isn't a live list. If you add or remove TODO items, you will need to run the task again to update the list.

## Building

Install a LaTeX distribution. I use TeX Live on both macOS and Windows. I build the document with LuaLaTeX, although I don't think I'm using any LuaLaTeX-specific features at this time. I suspect the document will build with regular pdfLaTeX as well. Do the build in the `src` folder by compiling `main.tex`. As usual, it is recommended to run the build multiple times (three is ideal) to ensure a consistent table of contents.

Note that, depending on precisely how you installed your LaTeX distribution, you may need to install some additonal packages before the document will build successfully. In particular, the document uses EB Garamond fonts, which may require installing the `ebgaramond` package.

## Questions


Gentle Reader,

Attached you will find Draft #1 of my story, "The Dunari" (working title). It is a science fiction story that I describe as "a first contact story on two levels." Here is a blurb I wrote about the story:

> Living on a desert planet around a red dwarf star, the dunari wrestle with their technological
> adolescence. Unexpectedly, they are visited by an advanced, star-faring civilization, the humans,
> who stumbled on their world looking for a place to build a scientific research facility. An uneasy
> relationship between the dunari and the humans unfold amid political and social uncertainty.
> Meanwhile a young, dunari mathematical genius and a human astro-physicist form an unlikely
> friendship and discover something so profound that it will forever change the way both species see
> themselves---and each other.

When I wrote the story I imposed three constraints on myself. Regardless of any future revisions, I intend to hold true to these constraints:

1. The entire story is told from the point of view of the dunari.
2. The entire story takes place on the surface of the dunari homeworld, Rujar.
3. Rujar orbits a red dwarf star, with all that implies.

I do have a longish list of questions for the Gentle Reviewers of this work. Please regard this list as just a starting point for discussion.

Here are my questions:

+ Are the dunari too human? In much sci-fi (e.g., Star Trek) the "aliens" are really just humans wearing funny makeup. On the other hand we want relatable characters in our stories. Do I get the balance between "alien-like" and "human-like" right? Considering the range of real life human cultures, how does Argenian culture fit into that spectrum?

+ Is Rachel too much of a Mary-Sue? By "Mary-Sue" I mean a character that is insufferably good with no real conflicts or development.

+ I feel like some of the minor characters have a lot of unrealized potential, particular Chark, Tusk, and Jernumia. Do these characters have interesting character arcs, or no?

+ Colty warms up to Rachel rather quickly. Is it too quickly? I feel like there are squandered character development opportunities there.

+ Do the characters have distinct voices? My skills at writing in different voices needs improvement. I feel like my characters in this story all sound too similar and suspiciously like me. What do you think?

+ The story opens with Chark, a minor character. We don't meet the main characters until somewhat later. Is this a problem?

+ One of the challenges of this story is in describing the effects of tidal locking. In a world where there is no day/night alternation, and the sun always stays in the same position, there would be no circadian rythms. This has surprisingly far reaching effects on dunari culture. I've found it very difficult to handle this. How successful do you think I've been?

+ When it comes to the balance of showing/telling I feel as if the story relies too much on telling right now. I'm aware of this, but if you find any places where it is particularly obvious or problematic, don't hesitate to call them out!

+ I info-dump in a few places. I've tried to keep the info-dumping brief and (hopefully!) at least somewhat interesting. Do you notice the info-dumping? Is it a problem?

+ One of my goals is to make the reader feel at home on Rujar and among the dunari living there (as Rachel ultimately does). To that end I want to paint a vivid picture of Rujar and Argenian culture. How successful do you think I've been? I realize addressing the show/tell balance will help here.

+ I make use of quite a few alien words. Although the story is clearly a "translation" from Argenian to English, alien words add flavor and help to create the right atmosphere. However, they can also be tedious to read. Do I get the balance right? Are there too many made up words? Not enough?

+ In Argenian culture all women have names that start with 'J'. This creates a lot of similar sounding J-names that can be confusing. Is this a problem? Right now I give names to even some transitory characters who probably don't deserve names. I might be able to reduce the "name load" by removing some unimportant names entirely. Should I give this some priority?

+ Do you feel like you have a good sense about what dunari look like? Do you understand the significance of their gestures and body language? I feel like this is an area that still needs significant work. It's hard to show and not tell when the reader doesn't understand the meaning of what is being shown!

+ Chapter 47 ("Colty and Rachel go to Varnok") could potentially be removed entirely without much impacting the rest of the story. Should the chapter be killed?

+ There is a pacing problem with Part 3. There is a significant time gap between Chapters 89 and 97. There is also a significant time gap between Chapters 101 and 103. In my view both of these gaps are currently too abrupt (and unclear). Chapter 97 could potentially be removed entirely (it's vestigial right now anyway), but doing that would make the gap after Chapter 89 particularly jarring. I'm not sure how to best handle this. Suggestions are welcome.

+ Is the climatic courtroom scene believable? I realize the case being handled would probably not be handled by the US Supreme Court, but of course the Argenian legal system is somewhat different. Is the scene exciting and dramatic? Or is the scene just tedious and predictable?

+ I make fairly heavy use of space breaks between scenes. Is that a problem? Should I be making a bigger effort to write smooth scene transitions without the abrupt breaks?

+ I see the main theme of the story as being spiritual. I want to leave the reader reflecting on how we are connected with the larger universe. Did it work? What feeling do you have for the religious practices in Argenian culture?

+ When did you realize the chapters were numbered by prime numbers? When did you understand the significance of that?

Finally, I'd like to thank you for your time in reading and reviewing my work. I do appreciate it. I've enjoyed writing this. I hope you enjoy reading it.

Peter Chapin  
peter@pchapin.org  

