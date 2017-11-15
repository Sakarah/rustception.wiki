

Module **lexer** offers a struct Lexer to recognize Rust language, that has two public functions :
* `pub fn new<'b>(input: std::str::Chars<'b>) -> Lexer<'b>` 
It takes an input which is an iterator over a <code>str</code> (simply use <code>std::str::chars()</code>) and creates a Lexer which lex the input.
  
* ` fn next(&mut self) -> Option<Token> ` This is the implementation of the Iterator traits. Making our lexer an iterator. It returns the next token in the input.

Here is the list of all tokens that are recognize : 
```rust
    pub enum Token
    {
        Integer(i32),
        Identifier(String),
    
        // "string"
        StringLitteral(String), 
    
        // Keywords
        Else, False, Fn, If, Let, Mut, Return, Struct, True, While,
    
        // =, ., *, :, ;, ,, '
        Eq, Dot, Star, Colon, SemiColon, Comma, Apostrophe,
 
        // +, -, /, %, &&, ||
        Plus, Sub, Div, Mod, And, Or, 
    
        // ==, !=, >=, <=
        DoubleEq, NotEq, Geq, Leq,
    
        // !, &
        Not, Ref,
    
        // Brackets
        LeftParen, RightParen,      // ()
        LeftBrace, RightBrace,      // {}
        LeftBracket, RightBracket,  // []
        LeftChevron, RightChevron,  // <>
    }
```