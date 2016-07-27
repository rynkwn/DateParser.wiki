`NaturalDateParsing` is the heart of this gem, handling all the mechanics of parsing. It strongly assumes having cleaned text from `DateParser`.

# Major Methods in NaturalDateParser

* `interpret_date(txt, creation_date = nil, parse_single_years = false)`

`interpret_date` iterates through the text string in **O(n)**, creating subsets to pass on to `parse_three_words`, `parse_two_words`, and `parse_one_word` in order.

* `parse_one_word(word, creation_date = nil, parse_single_years = false`

Parses a single word and returns a Date object.

* `parse_two_words(words, creation_date = nil)`

`words` is an array of two strings, both downcased, stripped words. Returns a Date.

* `parse_three_words(words, creation_date = nil)`

`words` is an array of two strings, both downcased, stripped words. Returns a Date.


# Helper Functions in NaturalDateParser