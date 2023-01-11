# `re.sub()`

(credit: Omario Corral)

## Brief description

Returns a string after replacing matched pattern in a string with a replacement.

### [Link to documentation](https://docs.python.org/3/library/re.html#re.sub)

## When to use

re.sub() is useful when changing all occurrences of a pattern of strings to either a new string or removing them entirely. 

## General syntax

re.sub(pattern, repl, string, count=0, flags=0)

## Example
import re

phone_no = '(212)-456-7890'
pattern = '\D'
result = re.sub(pattern, '',phone_no)

print(result)

Output: 2124567890

# `re.findall()`
(credit: Max K.)

## Brief description

The function returns a list of regex matches in a string. If your regex pattern has groups, then the function will return a list of tuples where each tuple is a match, and each element in the tuple corresponds to a particular group in the regex pattern.

### [Link to documentation](https://docs.python.org/3/library/re.html#re.findall)

## When to use

re.findall() is helpful if you're looking for a particular pattern of characters in a string.

## General syntax

`re.findall(regex_pattern, string)`

## Examples


```py
re.findall(r'\bf[a-z]*', 'which foot or hand fell fastest')
```

This example would return all words starting with `f` as a list: `['foot', 'fell', 'fastest']`


```py
re.findall(r'(\w+)=(\d+)', 'set width=20 and height=10')
```

This example would return a list of tuples corresponding with the two groups in the regex pattern: `[('width', '20'), ('height', '10')]`


# `re.search()`

## Brief description

### [Link to documentation](link here)

## When to use

## General syntax

## Example


# `re.match()`

## Brief description

### [Link to documentation](link here)

## When to use

## General syntax

## Example


# Metacharacters

## Brief description

### [Link to documentation](link here)

## When to use

## General syntax
- `\d` or `[0-9]`: numbers
- `[A-Z]`: uppercase alpha (any; can do subsets like [ABC])
- `[a-z]`: lowercase alpha
- `\w`: alphanumeric (so numbers of letters)
- `+`: match one or more appearances
- `*`: match any number
- `^`: match at beginning of string or line
- `$`: match at end of string or line
- `{x, y}`: match a pattern of length between x and y

## Examples
1. If we have several usernames---`jhaber-zz`; `jhaber-zzz`; `jhaber-zzzz`---could do `[a-z]+-z+` to match all versions
2. To capture numbers that look like ages and could be length 1-3, write as `\d{1,3}`