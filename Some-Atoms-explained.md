# Some Atoms explained (WIP)

Jelly has *many, many* built-in functions called **Atoms**. Some of them are pretty easy to understand since they perform basic tasks, but some are harder to get at first sight. On this page, we'll explain how certain atoms work, as well as when and how they should be used. 

#### Mold (`ṁ`)

This is a dyad which typically takes two arguments: two arrays, and gives the first one the same shape (element distribution) as the other one. To understand it a bit better, you can [Try it online!](https://tio.run/##y0rNyan8///hzsb///9HG@oY65jqmOmY61joWOoY6BgaxP6PjjYCiprE6kSb6JgBSTMdU1OggFFsLAA)

#### Uneval (`Ṿ`)

This basically converts its argument to a String, but its description from the Atoms page is quite weird.

#### Cartesian Product (`p` or `Œp`) and Cartesian Power (`ṗ`)

+ `p` is a dyad which returns the [Cartesian product](https://www.google.ro/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=0ahUKEwiIg-rcurLXAhWDDcAKHed1B1QQFggvMAI&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FCartesian_product&usg=AOvVaw0PjrsSpz58JAf2DTcDcdlH) of its arguments. It basically returns the list of all the tuples **(a, b)** such that **a** is an element of **x** and **b** is an element of **y**.

+ `Œp` gets all combinations of **z**, which have the same length as **z**. [Try it online!](https://tio.run/##y0rNyan8///opIL///9HG@oY6ZjGAgA) to get the hang of it.

+ `ṗ` is a dyad which returns all possible lists of length **y** filled with elements of **x**. Since it is quite hard to describe it properly, [Try it online!](https://tio.run/##y0rNyan8///hzunG////jzbUMdIx1jHRMY0FAA) also helps!