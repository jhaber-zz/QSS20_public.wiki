# `itemize` and `enumerate`

## Brief description

`itemize` creates an unordered, bullet point list.

If you want an ordered, numbered list, use `enumerate`.

### Link to Documentation
[https://www.overleaf.com/learn/latex/Lists](https://www.overleaf.com/learn/latex/Lists)

## When to use
Use `itemize` and `enumerate` to organize points of information in a LaTeX file or reflect the numbers/letters for problems on an assignment.

## General syntax
```latex
\begin{itemize}
\item Words
\item More stuff
\end{itemize}
```
Fun Fact: You can create tiers (such as 1. 2. 3. and a. b. c.) by opening a second enumerate within the first. 

```latex
\begin{enumerate}
\item Number 1
\begin{enumerate}  % open the second tier within the list
\item Letter A
\item Letter B
\end{enumerate}  % this closes the lettered enumerates
\item Number 2
\end{enumerate}  % this closes the numbered enumerates
```

## Example


# `table`

## Brief description

Latex tables can seem over-complicated compared to MS Words. On the other hand they are easy to standardize across documents and almost all programming languages can print results directly into .tex files.

### Link to documentation 
[Overleaf detailed wiki on tables](https://www.overleaf.com/learn/latex/Tables)

## When to use
Use them to explain results or regressions, report summary statistics and whenever you think there is information to condense in an easy way

## General syntax

Use `&` to separate between cells and `\\` to finish your line. Note you will need to tell latex the number of columns in when you call the `tabular` function. You can change almost any aspect of the table. 

## Example

We report an example of a standard table with 3 columns and 3 rows. Note that the text inside the cells is centered, this is because we use the `{c|c|c}` command to define columns. We could change this to `{l|l|l}` to left-justify text.

```latex

\begin{tabular}{ c |c c c }
	Indicator & Italy & North & South and Islands \\
	\hline
	Population below subsistence in 1861& 44\% & 37\% & 52\% \\ 
	Life expectancy (years) & 33 & 33.8 & 31.9 \\ 
	\hline 
\end{tabular}

```

(credit: Giulio Frey)
# `figure`

## Brief description

### [Link to documentation](link here)

## When to use

## General syntax

## Example