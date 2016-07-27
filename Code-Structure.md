`NaturalDateParsing` is the heart of this gem, handling all the mechanics of parsing. It strongly assumes having cleaned text from `DateParser`.

`NaturalDateParser` has these methods:
```ruby
* interpret_date(txt, creation_date = nil, parse_single_years = false)
* parse_one_word
```