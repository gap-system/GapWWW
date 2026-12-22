---
title: FAQ
layout: faq
nav_order: 9
permalink: /faq/
---

If your question is not answered here, see
[Help & Community]({{ site.baseurl }}/contact/) for where to ask. Two other
collections of answers are Alexander Hulpke's
[Some GAP Questions](https://www.math.colostate.edu/~hulpke/GAPQA/), mostly from
the GAP Forum, and David Joyner's
[How do I construct ... in GAP?](https://yetanothermathblog.com/the-toric-package-for-gap/how-do-i-construct-in-gap/).

# Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Getting started

### How do I find the function I need?

Type `?` followed by a topic to look it up in the manuals from inside GAP. `?`
finds entries that start with the topic, `??` those that contain it anywhere:

```gap
gap> ?SylowSubgroup
gap> ??sylow
```

Pressing the Tab key completes the name of a function or variable; pressing
it twice lists all completions. See {% include ref.html label="The Help System" text='help system' %}.

### How do I install, load or update a package?

GAP comes with many [packages]({{ site.baseurl }}/packages/). Load one with
{% include ref.html label="LoadPackage" text='`LoadPackage`' %}:

```gap
gap> LoadPackage("digraphs");
true
```

If this returns `fail`, then `DisplayPackageLoadingLog();` often shows why. A
common reason is that the package has to be compiled first; see the
[installation instructions]({{ site.baseurl }}/install/).

To install a package that is missing, or a newer version, use
[PackageManager](https://gap-packages.github.io/PackageManager/), which comes
with GAP:

```gap
gap> LoadPackage("PackageManager");
gap> InstallPackage("digraphs");
```

### How can I customise GAP?

Set user preferences, for example to use colours in the terminal:

```gap
gap> SetUserPreference("UseColorsInTerminal", true);
```

To keep such settings, put them into the file `gap.ini` in your user-specific
{% include ref.html label="GAP Root Directories" text='GAP root directory' %}, usually `~/.gap`; calling
`WriteGapIniFile();` creates this file for you. Your own functions and
abbreviations go into the file `gaprc` in the same directory. See
{% include ref.html label="The gap.ini and gaprc files" %}.

### Which editor can I use for GAP programs?
{: #where-is-the-gap-file-editor-how-do-i-save-gap-programs}

GAP programs are plain text files, so any text editor will do. These support
GAP syntax highlighting:

| Editor | Platforms | GAP support |
|--------|-----------|-------------|
| [Visual Studio Code](https://code.visualstudio.com/) | Linux, macOS, Windows | [extension](https://marketplace.visualstudio.com/items?itemName=gap.gap) |
| [Vim](https://www.vim.org/) | Linux, macOS, Windows | files in the directory `etc/vim` of the GAP installation, see {% include ref.html label="Editor Support" %} |
| [Emacs](https://www.gnu.org/software/emacs/) | Linux, macOS, Windows | [gap-mode](https://melpa.org/#/gap-mode) |
| [Kate](https://kate-editor.org/) | Linux, macOS, Windows | built in |
| [Notepad++](https://notepad-plus-plus.org/) | Windows | [gap.xml](https://web.archive.org/web/20250916203124id_/http://dev.quendi.de/gap/gap.xml), to be imported via "Define your language..." in the "Language" menu |
| [PSPad](https://www.pspad.com/) | Windows | built in; [alternative](https://gist.github.com/olexandr-konovalov/68cea8bd9332a06e08b1#file-gap-ini) |
| [BBEdit](https://www.barebones.com/products/bbedit/index.html) | macOS | [language module](https://web.archive.org/web/20211201181750id_/http://dev.quendi.de/gap/GAPLanguageModule.plist), to be placed in `~/Library/Application Support/BBEdit/Language Modules` |
| [Smultron](https://www.peterborgapps.com/smultron/) | macOS | [syntax file](https://gist.github.com/olexandr-konovalov/9a71271870728a448982#file-gap-plist) |

Name your files `.g`, or `.gd` and `.gi` in packages, and load them with
{% include ref.html label="Read" text='`Read`' %}. On Windows, too, the path separator within GAP is `/`:

```gap
gap> Read("d:/gapfiles/program.g");
```

### How do I cite GAP?

See [How to cite GAP]({{ site.baseurl }}/cite/).

## Working in a GAP session

### What does the prompt `brk>` mean?

An error occurred and GAP has entered a {% include ref.html label="Break Loops" text='break loop' %}, where you can
inspect the variables of the function that failed. Type `quit;` to return to
the normal prompt `gap>`. (`QUIT;` in capital letters exits GAP.)

If instead you see the prompt `>`, GAP is waiting for the rest of your input,
most often a missing semicolon, closing bracket or quotation mark.

### How can I avoid or stop excessive output?
{: #how-can-i-avoid-excessive-output}

End the command with two semicolons `;;` to suppress its output. If GAP is
already printing, press Ctrl-C and then type `quit;`.

If later output is indented strangely, this command repairs it; you may have
to repeat it:

```gap
gap> Print("\<\<\<\<\<\<\<");
```

### How can I save my GAP input and output?

- {% include ref.html label="LogTo" text='`LogTo("session.log");`' %} records everything you see from then on in the
  given file, overwriting its previous contents. `LogTo();` stops this.
- Write longer pieces of code in a file and load it with
  {% include ref.html label="Read" text='`Read("program.g");`' %}.
- {% include ref.html label="SaveWorkspace" text='`SaveWorkspace("my.ws");`' %} saves all variables. Start GAP with
  `gap -L my.ws` to continue from there. This only works with the same version
  of GAP, on the same type of computer, and not with every package loaded.

### How do I run a GAP program without interaction?

```sh
gap -q --quitonbreak program.g -c 'QUIT;'
```

Here `-q` suppresses the banner, `--quitonbreak` makes GAP exit on an error
instead of waiting for input in a break loop, and `-c 'QUIT;'` exits at the end.
See {% include ref.html label="Command Line Options" %}.

### How do I keep GAP running on a remote server?
{: #why-should-i-use-the-screen-program}

Use GAP over an `ssh` connection inside a terminal multiplexer such as
[tmux](https://github.com/tmux/tmux/wiki) or
[screen](https://www.gnu.org/software/screen/). Your session then survives if
the connection breaks or you close it. With `screen`, press Ctrl-A and then D to
detach, and enter `screen -r` to return; with `tmux`, press Ctrl-B and then D, and
enter `tmux attach`.

### Why does the time a computation takes vary so much?
{: #when-i-use-time-or-runtime-or-the-profiler-to-determine-how-long-a-piece-of-gap-code-takes-the-answers-can-vary-significantly-why-is-this}

- **Stored results.** GAP objects remember what was computed about them. A second
  `Size(g)` takes no time; to repeat a measurement, create the group anew.
- **Random methods.** Some algorithms make random choices and may be more or less
  lucky. To get the same choices each time, reset both random sources first:

  ```gap
  gap> Reset(GlobalMersenneTwister, 1);; Reset(GlobalRandomSource, 1);;
  ```
- **Garbage collection.** It runs whenever memory runs out. Call
  `GASMAN("collect");` before each measurement.
- **Resolution.** `time` counts milliseconds, so repeat short computations many
  times and measure the total.
- **Caches** for method selection and in the CPU make a first run slower.

## When something goes wrong

### I think I found a bug.

See [Reporting issues]({{ site.baseurl }}/issues/).

### What does "Error, no method found!" mean?

GAP knows the operation you called, but not for these arguments. For example,
the integers mod 15 are a ring, not a group:

```gap
gap> SylowSubgroup(Integers mod 15, 3);
Error, no method found! For debugging hints type ?Recovery from NoMethodFound
Error, no 1st choice method found for `SylowSubgroup' on 2 arguments
```

Check the order and the types of the arguments: `ShowArguments();` in the break
loop prints them. Other causes are that a package providing the method is not
loaded, or that GAP does not yet know a property the method requires, for
example that a group is finite. See
{% include ref.html label="Recovery from NoMethodFound-Errors" %}.

### Why does changing one list also change another?
{: #immutable}

An assignment does not copy a list; it gives the same list a second name:

```gap
gap> a := [1, 2, 3];; b := a;;
gap> b[1] := 9;;
gap> a;
[ 9, 2, 3 ]
```

Use {% include ref.html label="ShallowCopy" text='`ShallowCopy`' %} to get a new list. Its entries are still
shared, so for a matrix or another nested list use {% include ref.html label="StructuralCopy" text='`StructuralCopy`' %}.

The opposite problem is `Error, List Assignment: <list> must be a mutable list`:
many functions return *immutable* lists, whose properties GAP can safely store.
`ShallowCopy` also gives you a list you can change. See
{% include ref.html label="Mutability and Copyability" %}.

### My calculation does not finish, or GAP runs out of memory.
{: #my-calculation-does-not-finish-or-gap-runs-out-of-memory}

Some harmless-looking commands are very expensive, for example isomorphism tests,
finding all subgroups, listing all elements, and most computations with finitely
presented groups. Often the task can be recast:

- **Change the representation.** Computations are usually fastest in pc groups
  (which exist only for solvable groups), then permutation groups, then matrix
  groups, and slowest in finitely presented groups. Convert with
  {% include ref.html label="IsomorphismPcGroup" text='`IsomorphismPcGroup`' %} or {% include ref.html label="IsomorphismPermGroup" text='`IsomorphismPermGroup`' %}.
- **Ask for less.** Use representatives of conjugacy classes instead of all
  elements or subgroups, or search for *p*-subgroups inside a Sylow subgroup.
- **Tell GAP what you know**, for example with `SetSize(g, n);` or
  `SetIsSolvableGroup(g, true);`. GAP does not check this, so a wrong value leads
  to wrong results.

If GAP stops with a message about memory, there are two cases:

- `reached the pre-set memory limit`: this limit protects your computer and is by
  default 3/4 of its memory. Type `return;` to continue with twice the limit, or
  start GAP with a higher one, for example `gap -o 32g`.
- `cannot extend the workspace any more`: the system has no more memory to give.

### My calculation with matrix groups is slow or runs out of memory.
{: #my-calculation-with-matrix-groups-is-slowruns-out-of-memory}

For most computations with a finite matrix group, GAP uses an isomorphic
permutation group, given by the action on a set of vectors.

1. Do the whole computation in the permutation group, and translate only the
   final result back:

   ```gap
   gap> g := GL(4, 3);;
   gap> hom := IsomorphismPermGroup(g);;
   gap> s := SylowSubgroup(Image(hom), 2);;
   gap> t := PreImage(hom, s);;
   gap> Size(t);
   512
   ```
2. A smaller set of points helps. Try
   {% include ref.html label="SmallerDegreePermutationRepresentation" text='`SmallerDegreePermutationRepresentation`' %} on the image, or
   choose a set of vectors yourself and use
   {% include ref.html label="The Permutation Image of an Action" text='`ActionHomomorphism`' %}. The vectors must span
   the space for the action to be faithful.

For large matrix groups over finite fields, the package
[recog](https://gap-packages.github.io/recog/) provides other methods.

## Groups

### How do I multiply group elements?
{: #how-do-i-perform-binary-operations-on-the-elements-of-a-group}

The group operation is always written `*`, whether the elements are
permutations, matrices or words in generators. Permutations act from the
**right**: `p*q` means first `p`, then `q`, and the image of a point `i` under
`p` is `i^p`.

```gap
gap> (1,2) * (2,3);
(1,3,2)
gap> 1 ^ ((1,2) * (2,3));
3
```

Many books multiply in the opposite order. Conjugation is `g^h = h^-1*g*h`.

### How do I enter my group?
{: #how-do-i-represent-my-group-in-gap}

- By permutations or matrices that generate it:

  ```gap
  gap> g := Group((1,2,3,4), (1,2));;
  gap> h := Group([[0,1],[-1,0]], [[0,1],[1,0]]);;
  ```
- By a presentation, as a quotient of a free group:

  ```gap
  gap> f := FreeGroup("a", "b");;
  gap> d := f / ParseRelators(f, "a2, b3, (ab)5");;
  gap> Size(d);
  60
  ```

  For larger computations, convert it with `IsomorphismPermGroup` or
  `IsomorphismPcGroup`.
- By name, for example `SymmetricGroup(5)`, `DihedralGroup(8)` (which has
  *order* 8) or `GL(3,4)`, or from a {% include ref.html label="Group Libraries" text='group library' %}, for example
  `SmallGroup(8,4)`.
- From other groups, with `DirectProduct`, `SemidirectProduct` or `WreathProduct`;
  see {% include ref.html label="Group Products" %}.

### How do I list the elements of my group?
{: #how-do-i-get-the-elements-of-my-group}

`AsList(g)` returns them, and `for x in g do ... od;` runs through them. For large
groups this takes a lot of time and memory; `ConjugacyClasses(g)` is often enough.

### How do I find the subgroups of my group?
{: #how-do-i-get-the-subgroups-of-my-group}

{% include ref.html label="ConjugacyClassesSubgroups" text='`ConjugacyClassesSubgroups`' %} finds all subgroups up to conjugacy:

```gap
gap> g := SymmetricGroup(4);;
gap> List(ConjugacyClassesSubgroups(g),
>         c -> StructureDescription(Representative(c)));
[ "1", "C2", "C2", "C3", "C2 x C2", "C2 x C2", "C4", "S3", "D8", "A4", "S4" ]
```

This is feasible for groups of moderate size, up to an order of about
10<sup>4</sup> to 10<sup>5</sup>, depending on the structure. For larger groups,
ask only for the subgroups you need, with
{% include ref.html label="NormalSubgroups" text='`NormalSubgroups`' %}, {% include ref.html label="SylowSubgroup" text='`SylowSubgroup`' %}, {% include ref.html label="HallSubgroup" text='`HallSubgroup`' %} or
{% include ref.html label="MaximalSubgroupClassReps" text='`MaximalSubgroupClassReps`' %}. To find the subgroups isomorphic to a given group, use
{% include ref.html label="IsomorphicSubgroups" text='`IsomorphicSubgroups`' %}.

### How do I identify a group?
{: #how-do-i-use-gap-to-identify-a-given-group}

- {% include ref.html label="StructureDescription" text='`StructureDescription`' %} gives a readable description:

  ```gap
  gap> StructureDescription(Group((1,2,3), (2,3,4)));
  "A4"
  ```

  It does **not** determine the group up to isomorphism, see below.
- `IdGroup` determines the group up to isomorphism, for all orders up to 2000
  except 512, 1024 and 1536, and for many larger ones:

  ```gap
  gap> IdGroup(Group((1,2,3), (2,3,4)));
  [ 12, 3 ]
  ```

  This means that the group is isomorphic to `SmallGroup(12, 3)`.
- {% include ref.html label="IsomorphismGroups" text='`IsomorphismGroups`' %} compares two groups. Note that `g = h` tests whether two
  groups have the same elements, not whether they are isomorphic.
- For a permutation group of degree `n`, `TransitiveIdentification` (degree at
  most 48; 32 and 48 need a separate download) and `PrimitiveIdentification`
  (degree below 8192) find its number `i` up to conjugacy in the symmetric group.
  It is then conjugate to `TransitiveGroup(n, i)` or `PrimitiveGroup(n, i)`.
- {% include ref.html label="IsomorphismTypeInfoFiniteSimpleGroup" text='`IsomorphismTypeInfoFiniteSimpleGroup`' %} names a finite simple group, and
  {% include ref.html label="DisplayCompositionSeries" text='`DisplayCompositionSeries`' %} shows the composition factors of any finite group.

### Can non-isomorphic groups have equal structure descriptions?

Yes. Two groups of order 16 share a description:

```gap
gap> Filtered([1..14],
>      i -> StructureDescription(SmallGroup(16, i)) = "(C4 x C2) : C2");
[ 3, 13 ]
```

Conversely, isomorphic groups in different representations can have different
descriptions. Use `IdGroup` or `IsomorphismGroups` to decide isomorphism.

### How do I work with additive groups?
{: #does-gap-support-additive-groups}

GAP's algorithms for groups need a multiplicative group. The integers mod 15 form a
ring and an additive group in GAP, but not a group:

```gap
gap> IsAdditiveGroup(Integers mod 15);
true
gap> IsGroup(Integers mod 15);
false
```

Use an isomorphic multiplicative group instead, here `CyclicGroup(15)`, or
`AbelianGroup([2, 4])` for a product of cyclic groups.

### How can I make GAP show the elements of a group as I write them?
{: #in-many-algebra-books-the-quaternion-group-is-a-group-on-8-distinct-symbols-ijk1-1-i-j-k-how-can-i-make-gap-use-these-elements}

Library functions such as `SmallGroup(8,4)` return a group in a form that suits
the computer. For your own notation, build the group from elements that are
displayed that way. For example, the quaternion group with elements ±1, ±*i*, ±*j*,
±*k* arises from the quaternion algebra, where `e` is the identity:

```gap
gap> q := QuaternionAlgebra(Rationals);;
gap> gens := GeneratorsOfAlgebraWithOne(q);
[ e, i, j, k ]
gap> g := Group(gens[2], gens[3]);;
#I  default `IsGeneratorsOfMagmaWithInverses' method returns `true' for [ i, j ]
gap> Elements(g);
[ (-1)*e, (-1)*i, (-1)*j, (-1)*k, k, j, i, e ]
gap> IsomorphismGroups(SmallGroup(8,4), g);
[ f1, f2, f3 ] -> [ j, i, (-1)*e ]
```

### Why does `PcGroupFpGroup` reject my presentation?
{: #i-have-a-finite-presentation-for-a-finite-polycyclic-group-when-i-tried-to-use-pcgroupfpgroup-to-convert-it-to-a-pc-group-i-received-an-error-message}

{% include ref.html label="PcGroupFpGroup" text='`PcGroupFpGroup`' %} does not compute a polycyclic presentation; it expects one. Use
`IsomorphismPcGroup` instead, which accepts any presentation of a finite solvable
group that is not too large:

```gap
gap> f := FreeGroup("b", "a");;
gap> g := f / ParseRelators(f, "a2, b3, b^a = b2");;
gap> PcGroupFpGroup(g);
Error, illegal relator a^-1*b*a*b^-2
gap> Image(IsomorphismPcGroup(g));
<pc group of size 6 with 2 generators>
```

Here `PcGroupFpGroup` fails only because the generators are in the wrong order. In a
polycyclic presentation, each relator is a power `g^m`, a commutator `Comm(h,g)` or a
conjugate `h^g`, where `h` comes after `g`, divided by a word in generators that
come after `g`. So it works with `FreeGroup("a", "b")`. See {% include ref.html label="Constructing Pc Groups" %}.

### How can I check whether a finitely presented group is nilpotent?
{: #how-can-one-use-gap-to-check-that-given-presentation-is-a-nilpotent-group-of-class-2-or-not}

The package [nq](https://gap-packages.github.io/nq/) computes the largest nilpotent
quotient, if there is one:

```gap
gap> LoadPackage("nq");;
gap> f := FreeGroup("a", "b", "c");;
gap> g := f / ParseRelators(f, "a243, b27, c9, [a,b]=a27, [a,c]=c3, [b,c]=b9");;
gap> q := NilpotentQuotient(g);
Pcp-group with orders [ 27, 9, 3, 9, 3, 3 ]
gap> NilpotencyClassOfGroup(q);
2
```

This does not yet prove that `g` itself is nilpotent, only that its largest nilpotent
quotient has class 2. If `g` is finite and small enough, compare `Size(g)` with
`Size(q)`. Otherwise, the package [kbmag](https://gap-packages.github.io/kbmag/) can
prove that `g` and `q` are isomorphic; its manual has an example. The
[AutPGrp](https://gap-packages.github.io/autpgrp/) package computes the automorphism
group of a finite *p*-group such as `q`.

GAP can only treat single groups, not a family such as "for all primes *p*".

### How do I compute the Schur multiplier of a finite group?
{: #how-can-one-compute-the-schur-multiplier-of-a-finite-group-by-gap}

{% include ref.html label="AbelianInvariantsMultiplier" text='`AbelianInvariantsMultiplier`' %} gives its abelian invariants, and
{% include ref.html label="EpimorphismSchurCover" text='`EpimorphismSchurCover`' %} a homomorphism from a Schur cover onto the group:

```gap
gap> AbelianInvariantsMultiplier(PSL(3,4));
[ 3, 4, 4 ]
```

For large permutation groups, the package
[cohomolo](https://gap-packages.github.io/cohomolo/) can be faster. It must be
compiled first.

### How do I compute with graphs and other combinatorial structures?
{: #is-gap-suited-for-studying-combinatorial-structures-and-finite-permutation-groups}

Use a package such as [Digraphs](https://digraphs.github.io/Digraphs/) or
[GRAPE](https://gap-packages.github.io/grape/) for graphs, or
[Design](https://gap-packages.github.io/design/) for block designs; see
[Graphs, Codes, and Designs]({{ site.baseurl }}/capabilities/graphs.html). For
example, the automorphism group of the Petersen graph:

```gap
gap> LoadPackage("digraphs");;
gap> Size(AutomorphismGroup(PetersenGraph()));
120
```

## GAP and other software

### Can I call GAP from another program?
{: #can-i-call-gap-functions-from-another-programme}

- **Julia:** [GAP.jl](https://github.com/oscar-system/GAP.jl), also part of
  [OSCAR](https://www.oscar-system.org/).
- **Python:** [SageMath](https://www.sagemath.org/) includes GAP and an interface to it.
- **C and C++:** GAP can be built as a library, `libgap`. You can only embed the
  whole system, not single functions.
- **Any language:** run GAP as a child process and communicate through pipes, or run
  it as a server with the package [SCSCP](https://gap-packages.github.io/scscp/).

### Where can I see the source code of a GAP function?

{% include ref.html label="PageSource" text='`PageSource`' %} shows it. For an operation with several methods, first find the one
that applies to your arguments with {% include ref.html label="ApplicableMethod" text='`ApplicableMethod`' %}:

```gap
gap> PageSource(IsomorphismGroups);
gap> PageSource(ApplicableMethod(DerivedSubgroup, [Group((1,2,3), (1,2))]));
```

The complete source is on [GitHub](https://github.com/gap-system/gap).
