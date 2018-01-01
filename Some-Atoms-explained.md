# Some Atoms explained (WIP)

Jelly has *many, many* built-in functions called **Atoms**. Some of them are pretty easy to understand since they perform basic tasks, but some are harder to get at first sight. On this page, we'll explain how certain atoms work, as well as when and how they should be used. 

#### Transpose with filler (`z`)

This is a dyad which returns the transpose (columns) of **x**, but filled **y** where certain elements are missing, up to the length of the longest column of **x**. To understand its functionality better, you can [Try it!](https://tio.run/##y0rNyan8/7/K4P///9HRhjpGOsY6JjqmsToQNozWMYmNBQA)

#### Any and all (`Ȧ`)

This is a monad that returns **0** iff **z** is empty or contains any falsy value when flattened, **1** otherwise.

#### Tighten (`Ẏ`)

This is a monad that returns **z** flattened by 1 level of nesting. 

For example, applied on `[[[5, 6, 7]], [4, 3]]`, this returns `[[5, 6, 7], 4, 3]`. [Try it!](https://tio.run/##y0rNyan8///hrr7///9HR0eb6iiY6SiYx8bqKESb6CgYx8YCAA)

#### Divmod (`d`)

This is a dyad that returns the list formed by the integer part of the division of **x** by **y**, as well as its remainder. Basically **[⌊x / y⌋, x % y]**, or using Jelly-like syntax **[x : y, x % y]**.

#### Mold (`ṁ`)

This is a dyad which typically takes two arguments: two arrays, and gives the first one the same shape (element distribution) as the other one. To understand it a bit better, you can [Try it!](https://tio.run/##y0rNyan8///hzsb///9HG@oY65jqmOmY61joWOoY6BgaxP6PjjYCiprE6kSb6JgBSTMdU1OggFFsLAA)

#### Uneval (`Ṿ`)

This basically converts its argument to a String, but its description from the Atoms page is quite weird.

#### Cartesian Product (`p` or `Œp`) and Cartesian Power (`ṗ`)

+ `p` is a dyad which returns the [Cartesian product](https://en.wikipedia.org/wiki/Cartesian_product) of its arguments. It basically returns the list of all the tuples **(a, b)** such that **a** is an element of **x** and **b** is an element of **y**.

+ `Œp` gets all combinations of **z**, which have the same length as **z**. [Try it!](https://tio.run/##y0rNyan8///opIL///9HG@oY6ZjGAgA) to get the hang of it.

+ `ṗ` is a dyad which returns all possible lists of length **y** filled with elements of **x**. Since it is quite hard to describe it properly, [Try it!](https://tio.run/##y0rNyan8///hzunG////jzbUMdIx1jHRMY0FAA) also helps!

#### Base decompression (`ṃ`)

This is very helpful when trying to convert an integer to a certain base, but also replacing plain numerical values with letter or whatever else you want to transliterate to. For example, if you want to convert the integer **120** to binary, but instead of `1111000`, you want to get `AAAABBB`, you can use `120ṃ“AB”` ([Try it!](https://tio.run/##y0rNyan8/9/QyODhzuZHDXMcnR41zP3/HwA "Jelly – Try It Online")). Another use case is converting to another base, but by using the letters in that base instead of a list of integers. For instance, if you want to convert **111** to hexadecimal, but using the hex digits, you might want to do the following: `111ṃØH`, and instead of `[6, 15]`, you get `5E` ([Try it online!](https://tio.run/##y0rNyan8/9/Q0PDhzubDMzz@/wcA "Jelly – Try It Online"))

#### Indexing (`ị`)

To begin with, Jelly is *1-indexed*. This means that the element at index **1** is the first element of a list, while the element at index **0** is the last one. The dyad `ị` is very useful in Jelly, and thus I want to explain it thoroughly. Let's analyse its description from the atoms page:

> Return the element of **y** at index **x % len(y)**. If **floor(x) and ceil(x)** aren't equal, return the elements of **y** at indices **floor(x) % len(y)** and **ceil(x) % len(y)**.

There are a few interesting features of this dyad:

 - Indexing is *modular*. This means that if the index you are trying to access is higher than the length of the list you are indexing in, Jelly automatically applies the modulo operation, and gives you the element of **y** at index **x % len(y)**.
 - If **x** is not an integer (*If **floor(x) and ceil(x)** aren't equal*), then Jelly gives you the elements located at indexes equal to the closest two integers to **x**, its flooring and its ceiling, naturally applying the modular rule above.

These features combined let us do a wonderful indexing trick: `.ị`. Apart from the indexing trick, this also uses a nice syntactic technique – using the fact that `.` without "arguments" defaults to `0.5`. As some might have guessed, this retrieves the first and last elements of a list, because **0.5** is not an integer, and thus it gives the elements at positions **0** and **1**, which are the last and the first respectively. This functionality can be extended to retrieve the minimum and maximum of a list, by sorting the list first: `Ṣ.i`.

[Try it!](https://tio.run/##y0rNyan8/1/v4e7u////RxvqGOkY65jEAgA "Jelly – Try It Online")