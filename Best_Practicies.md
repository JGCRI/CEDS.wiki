*Drawn in large part from:* [Best Practices for Scientific Computing (Wilson etal 2014)](http://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.1001745)

# Programing Best Practices

## Table Of Contents

  [1. Introduction](#bp-intro)
  
  [2. Write code for humans not computers!](#bp-code-for-humans)
  
  [3. Tips for writing code for humans](#bp-writing-code)
  
  [4. Documenting code](#bp-documenting)
  
  [5. Writing Modular code](#bp-modular)
  
  [6. Plan for Mistakes](#bp-errors)
  
  [7. Collaborate](#bp-collaborate)
    
## <a name="bp-intro">1. Introduction </a>
These practices will:

* Save you time overall
* Result in more reliable code
* Be better for your collaborators, particularly **Future You**


## <a name="bp-code-for-humans">2. Write code for humans not computers!</a>

Code should be written knowing that someone, including **Future You**, will read with no background (or memory) of what was going on at the time.

* No Suspense! (This good for mystery novel, BAD for coding and code documentation.)
* Except for the no suspense rule, think of this as writing a book/chapter/paragraph

### A few things we know about humans
* Have limited working memory
* Attention is easily drawn (or distracted) to inconsistent patterns
* Often impatient/time limited

### Therefore: 
* Don’t assume reader has read the previous 5 chapters. Reader needs to be able to understand the purposes and design of any particular segment without reading everything that came before.
* Don’t make reader hold more than a few items in memory at any given time
* Again, no Suspense (reader shouldn’t’ have to wait until end to find out what is going on!)
* Make formatting and style consistent and distinctive

***
### ** Re-read the previous bullet points but insert “coder” instead of reader.
* The principle of "writing for humans includes the human that is yourself.
* These techniques will help you code more effectively and accurately


## <a name="bp-writing-code">3. Writing good code (for humans)</a>

### Write Modular Code
A core concept of good coding is to break up code into smaller more digestible bits. This generally means breaking a task into a number of distinct, easily understood functions. This also means breaking a long block of code up into distinct blocks, even within one function. But if code gets too long, consider breaking this into a number of smaller functions.

The GCAM Data System Rewrite (DSR) project is one example of both of these approaches. The overall design is highly modular (e.g., split in small chunks that produce specific outputs). Also, each code chunk follows a similar pattern of code blocks (e.g. purpose documented at the top, files read in, then processing, and output at the end), with a certain level of required documentation, including units, required.

[Example DSR "chunk"](https://github.com/JGCRI/gcamdata/blob/master/R/zchunk_L115.nh3_an_R_S_T_Y.R)

Note how the documentation in this example explains what is happening - you don't have to understand the details of each code segment to understand the structure and purpose of each part.

Other code projects will have different style guidelines, for example: [CEDS Example code](https://github.com/JGCRI/CEDS-dev/blob/master/code/module-A/A3.2.Adjust_Shipping_Fuel_Cons.R), but the general intent is similar.

We'll come back to [Writing Modular code](#bp-modular) below.

### Use Meaningful Names
The following code:

```
x = 4.5
for i = 1, 20 {
```

is ***not helpful***, and does not help anyone understand what is going on. 

Instead the following code:

```
initial_fish_stock = 4.5
for ocean_levels = 1, 20 {
```

tells the reader much more about what is going on.

### Use Consistent Formatting Conventions

Each project should file a consistent set of coding guidelines, which lay out formatting conventions for variables, functions, constants, documentation, indentation, and so on. (Note, variables and functions should have a different format!)

> Borrow a coding style guide from an existing project and, if needed, adapt that to your own project needs.

One example of a commonly used style, which is to denote constants with capital letters. For example:

`OCEAN_BASINS = 4`

With this as a standard, the user is reminded whenever this quantity is used that it is a constant and not a variable that can be changed. (e.g. reducing the number of pieces of information that need to be in working memory.) Also, even if this isn't enforced by the code (for example in R), the user is less likely to write:

`OCEAN_BASINS = OCEAN_BASINS + 1` - ***NO!***

Also, with this coding standard, a code reviewer is more likely to flag this for revision.

## <a name="bp-documenting">4. Documenting code </a>

### Embed documentation in the code
Most readers wont make it to a separate document, so to the extent possible embed documentation within the code. 

* Your comment lines will more likely be than your code! So make them useful and readable.
* In the code examples linked above you'll note both longer documentation blocks describing the "big picture" (of either the code file or some segment of that file) and shorter documentation lines that describe specific steps.
* Long derivations and data descriptions may need to be in a separate document - keep those documents as close to the code as possible (e.g. in the same repository), but that doesn't eliminate the need for documentation within the code and embed permanent links (relative or absolute) to these documents if possible.

### Document design and purpose not mechanics
Good documentation is meant to help readers understand the code. Describe what a function is doing and write down reasons for key design decisions.

If you find yourself writing a long text describing the operation of a piece of code consider breaking that code up into smaller, more understandable pieces.

* This makes the code easier to understand
* This also will help avoid errors and problems buried in the middle of a complex calculation. (e.g. better to "show your work" and break into smaller pieces.)

### Document purpose of functions and function arguments
The purpose of any function/sub-routine should be documented along with a description of all arguments. Do this **as you write the function** so you are clear as to what you writing this function for!

* Describe any limits on valid values for arguments
* Describe use of any optional parameters


### Consider use of a documentation generator
Programs such as Doxygen, Javadoc, etc. extract comments to generate program documentation.

We've not consistently done this at JGCRI, but others have found this useful. 

Even if you don't actually use the documentation generator, the documentation formats can still be useful. (e.g. in GCAM use of Doxygen style comments have resulted in consistent and more fully documented code even though we have rarely actually used the system to generate separate documentation).

### Documentation should not be an afterthought
Write documentation before and as you code, not afterward. 

* Documenting as you go, and before you write code segments, relieves your working memory of having to store information. 
* Write down in comment lines what your current code block is going to accomplish, and what the next code block is going to do.

## <a name="bp-modular">5. Writing Modular code </a>

As code gets longer, its harder to keep track of context and flow. A key technique for good coding is to break things into smaller functions. Instead of one long block of code, you want to aim for a short, high level program that calls functions. For example the following:

```
program create_fishing_projection()

  read_historical_data()

  read_projection_scenario()

  calculate_historical_trends()

  extend_trends_into_future()

  check_for_outliers()

  write_output()

```

is much clearer than a 5-page code chunk that does everything in one block.

Breaking up into modules requires thinking through how information is stored and passed between functions. Doing this will result in more reliable code.
 
### Plan ahead
There are different approaches to coding, but just like writing a paper, it is generally very useful to first write down an outline of what your code needs to do to help structure and organize your work. 

### Follow the DRY Principle - "Don't Repeat Yourself"
Anything, either code or data, that occurs in more than one place is going to be more difficult to maintain and increases the chance of errors.

#### Data should appear only once
There should be only one authoritative representation of any data in the system.

 * Conversion values should be defined once and this value used throughout.
 * Coordinate and unit systems and other reference data should be clearly defined.

A corollary to this is that if a (non-constant) data item is changed as a result of a calculation, make sure the code and data are structured in a way that this change will be consistently available wherever this data item will subsequently be needed throughout the system.
> If this is not the case, then a re-design is likely necessary.

#### Re-use functions instead of copying code
If you find yourself copying a chunk of code block from one place to another, this may be a good occasion to create a function that performs those operations.

* If the function is well-named this also means that the functionality can be remembered (and referenced) as one single chunk (e.g., less stress on working memory)
* This has the additional benefit that is is easier to check for argument validity and emit errors if bad values are found. (see below)

## <a name="bp-errors">6. Plan for Mistakes</a>

Your code will eventually have mistakes! A number of practices will help reduce mistakes and make it easier to debug.

> Modular programing is a first step! Breaking code into smaller chunks makes it easier to check that each piece is doing what its supposed to.

### Add assertions. Everywhere. Particularly in functions.

Assertions are checks a chunk of code is getting values that are valid for the operations that are being performed. As you write code, ask yourself *under what conditions will this fail*, and then write assertions to check for those conditions.

**For most scientific codes, if a necessary condition is not met the code should error and stop. Otherwise you risk getting an invalid result.**

Some example conditions to check for:

* data exists
* value <> 0
* value > 0
* value is numeric
* value is within [range]

Such checks should be common within functions that you write! 

> Assertions can make up a sizeable fraction of the code in well-
written applications, just as tools for calibrating scientific instruments can make up a sizeable fraction of the equipment in a lab (Wilson et al 2014).

In addition to helping avoid invalid results, assertions simplify debugging since you have a point to start from if an error occurs. 

They also serve as additional functional documentation, delineating the conditions under which a function is valid.

### Check for data consistency 
We often use code for data processing. Look for these opportunities to check that data is consistent as a calculation proceeds and put in assertions that check.

In many cases for physical quantities data is additive, so as processing proceeds you can check that disaggreated data add up to totals.

* This can be particularly useful when reading and processing input data. You can sometimes check that your sum adds up to the "total" line in the original data.

Many physical quantities should always be positive, so check that they remain so after manipulation.

Check outputs as well as inputs for consistency. 

### Write out diagnostics

For data processing, diagnostic messages and output files can be very valuable for debugging and code checking.

For example, have any categories been dropped or not processed?

*Log files* are an important diagnostic tool for processing codes.

*Write out diagnostic graphs* (line graphs for time series, scatter graphs for some data types). Can be useful for detecting discontinuities and outliers.

### Use unit testing 
When you design a function, consider if there is a known input/output relationship that can be used as a unit test. Most modern software systems have unit testing libraries that can be integrated into code. 

Even if you don't formally incorporate unit testing into your code, the concept is still useful for code testing. Use a simplified test case to check that your code produces a reasonable result. 

A variant on this for code that processes complex data is to trace through from input to output a straightforward example (e.g. a sector that has only one technology, etc.).

If you find a bug, turn that into a test case through use of unit testing or assertions.

## <a name="bp-collaborate">7. Collaborate </a>
### Always use code review.

Do this even if not working on a team. Getting someone else to comment on your code is incredibly valuable. 

Also, knowing someone else will look at your code (this month, not eventually) will encourage good programing techniques.

Don't be shy, **use code review!**

### Pair programing
>in which two developers sit together while writing code. One (the driver) actually writes the code; the other (the navigator) provides real- time feedback and is free to track larger issues of design and consistency. Several studies have found that pair programming improves productivity (Wilson et al. 2014)

Even if done only for a short time, or when tackling a tricky program, this helps you "get out of your own head" and the overall effort can benefit from the interaction.

### Use Version Control

Use version control for any software project. Even if the repository is only on your machine. 

Then if you do need to collaborate, the repository can easily be put on-line. (The on-line repository also serves as an off-site backup, but you already have automatic, off-site backup, right? If not set that up *right now*.)