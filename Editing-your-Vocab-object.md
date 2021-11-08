The `nephosem` module includes a `Vocab` class based on a dictionary, where the keys are the lemmas (in whatever unit you have decided) and the values, their frequencies in a corpus. In these examples, `myvocab` will stand for an instance of the `Vocab` class.

# Get a Vocab

You can load an existing Vocab with

```python
from nephosem import Vocab
myvocab = Vocab.load('/path/to/vocab')
```
The `semcloud` module offers a wrapper that checks if your filename exists, loads it if it does, and otherwise creates a new vocabulary based on the information in the `settings` argument and saves it to that file (with `myvocab.save('/path/to/vocab')`.

```python
myvocab = loadVocab(`/path/to/vocab`, settings)
```

# Filtering

You can filter a vocabulary with a frequency threshold (e.g. 300) like so:

```python
filtered_vocab = myvocab[myvocab.freq > 300]
top50 = myvocab[:50] # you can also select the 50 most frequent like this
```

You can also use [regular expressions](https://regexr.com/) on names of the items to filter your vocabulary:

```python
filtered_vocab = myvocab[myvocab.match('item', '^..+/N.*')] # for all items with POS starting with N
```

If you have a list of items, as you could receive from `myvocab.get_item_list()`, you can use it to get a subset with `myvocab.subvocab(list_of_items)`. If one of the items is not present in the vocabulary, it *will* be included in the subset, with frequency 0.

```python
list_of_items = ['item1', 'item2', 'item3']
myvocab.subvocab(list_of_items)
```
If you feel comfortable manipulating Pandas dataframe, you can transform the vocabulary list into a dataframe with `myvocab.dataframe` and then feed the output back to `Vocab()` to turn it into a `Vocab` object again.

## A note on regular expressions

I suggest trying out the regular expressions before using it in blanket selections. For that purpose you can import the `re` library and use `re.match(pattern, string).group(0)`. If you obtain an output AND it matches what you expected, then you can use the pattern for your regex searches. For example, if I want a pattern that extracts the first three small-caps letters in a string, and all of them if the string is shorter, I could try this:

```python
test_pattern = '[a-z]{,3}'
re.match(test_pattern, 'longstring').group(0) # returns 'lon'
re.match(test_pattern, 'so').group(0) # returns 'so'
re.match(test_pattern, 'aM').group(0) # returns 'a' because it stops with the first upper case
```

## Dictionaries and lists

Even though the `Vocab` class is based on a dictionary, it is possible to slice it with indices based on a descending-frequency order: `myvocab['word']` will return the 'word' item in the vocabulary, and `myvocab[3:5]` will return the third and fourth most frequent items.

However, when you obtain the list of items with `myvocab.get_item_list()`, by default they are sorted in ascending *alphabetical* order:

```python
myvocab[3:5].get_item_list() != myvocab.get_item_list()[3:5]
```

If you want to obtain the item list in descending frequency order, you must specify different values for the arguments of the `get_item_list()` method:

```python
myvocab.get_item_list(sorting = 'freq', descending=True)
```

Finally, remember that selecting from a dictionary is much more efficient than selecting from a list. For example, if you want to identify the items in list `A` that are present in `myvocab`, the comprehension list `[x for x in A if x in myvocab]` is faster than `[x for x in A if x in myvocab.get_item_list()]` (especially if the vocabulary is very large).