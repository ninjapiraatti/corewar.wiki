### Lexical analysis

Summary of the wikipedia page about lexical analysis: https://en.wikipedia.org/wiki/Lexical_analysis

* **lexical analysis** - process of converting a sequence of characters into a sequence of tokens
* **token** - a string with an assigned and identified meaning
* **lexer** - program that performs lexical analysis
* **parser** - analyzes the syntax
* two stages
    * **scanning** - segments input string into syntactic units (lexemes) and categorises these into token classes
    * **evaluating** - converts lexemes into processed values
* **lexeme**
    * sequence of characters in the source program that matches the pattern for a token and is identified as an instance of the token by the lexical analyser
* **token**
    * string with an assigned and thus identified meaning
    * structured as a pair consisting of a token name (category of a lexical unit, etc identifier, separator, comment) and token value
* **lexical grammar**
    * a set of rules which defines the lexical syntax
    * consists of regular expressions
    * define the set of possible character sequences (lexemes) of a token
    * white space and comments
        * two important lexical categories
        * defined in the grammar and processed by the lexer
        * may be disregarded (not producing any tokens)
* **tokenisation**
    * process of dividing (and classifying) sections of a string of input characters
    * methods used to identify tokens:
        * regular expressions
        * specific sequences of characters termed a flag
        * specific separating characters called delimiters
    * categorising happens by character content or by context within the data stream
    * categories are defined by the rules of the lexer
    * categories are used for post-processing of the tokens either by the parser or by other functions in the program
    * lexical analyser reads a stream of characters, identifies the lexemes in the stream and categorises them into tokens (= tokenising)
    * tokenising is followed by parsing, and then the interpreted data may be loaded into data structures

### token categories

* name
* comment
* executable code
    * LABEL
    * INSTRUCTION
    * REGISTER
    * DIRECT LABEL
    * DIRECT
    * SEPARATOR
