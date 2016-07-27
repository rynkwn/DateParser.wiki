# What is this page for?

This page is meant to make the code structure of this gem easy to understand by providing an overview of the most critical methods and files. Ideally, this'll make forks and any modifications _you_ need to make a bit more straightforward.

# Code Structure:

`NaturalDateParsing` is the heart of this gem, handling all the mechanics of parsing. It strongly assumes having cleaned text from `DateParser`.

**Note:** As a rule of thumb, if the parameter is `word`, it's a String. If the parameter is `words`, then it's an array containing strings.

## Major Methods in NaturalDateParser

* `interpret_date(txt, creation_date = nil, parse_single_years = false)`

`interpret_date` iterates through the text string in **O(n)**, creating subsets to pass on to `parse_three_words`, `parse_two_words`, and `parse_one_word` in order.

* `parse_one_word(word, creation_date = nil, parse_single_years = false`

Parses a single word and returns a Date object.

* `parse_two_words(words, creation_date = nil)`

`words` is an array of two strings, both downcased, stripped words. Returns a Date.

* `parse_three_words(words, creation_date = nil)`

`words` is an array of two strings, both downcased, stripped words. Returns a Date.


## Helper Parse Functions in NaturalDateParser

These functions handle parsing specific cases, and are usually only called after the input passes some check.

* `slash_date(word, creation_date = nil)`

Given a single word, assumes the word (a string) is of the form XX/XX and returns the appropriate Date object. If not possible, returns `nil`.

* `month_day(words, creation_date = nil)`

Parses an array containing two elements (single words) on the assumption that the array is of the form ["MONTH", "DAY"]

* `numeric_single_day(word, creation_date = nil)`

Parses a single numeric date (1st, 2nd, 3rd, e.t.c.).

* `full_numeric_date(word)`

Parses a single word of the form XXXX-XX-XX, DD-MM-YYYY or MM-DD-YYYY