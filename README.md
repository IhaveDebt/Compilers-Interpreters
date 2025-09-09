use std::iter::Peekable;
use std::str::Chars;

// === Lexer ===
#[derive(Debug, Clone, PartialEq)]
enum Token {
    Number(i32),
    Plus,
    Star,
    LParen,
    RParen,
    EOF,
}

struct Lexer<'a> {
    input: Peekable<Chars<'a>>,
}

impl<'a> Lexer<'a> {
    fn new(input: &'a str) -> Self {
        Lexer {
            input: input.chars().peekable(),
        }
    }
    
    fn next_token(&mut self) -> Token {
        while let Some(&c) = self.input.peek() {
            return match c {
                '0'..='9' => self.lex_number(),
                '+' => {
                    self.input.next();
                    Token::Plus
                }
                '*' => {
                    self.input.next();
                    Token::Star
                }
                '(' => {
                    self.input.next();
                    Token::LParen
                }
                ')' => {
                    self.input.next();
                    Token::RParen
                }
                ' ' | '\n' | '\t' => {
                    self.input.next();
                    continue;
                }
                _ => panic!("Unknown character: {}", c),
            };
        }
        Token::EOF
    }
    
    fn lex_number(&mut self) -> Token {
        let mut num = 0;
        while let Some(&c) = self.input.peek() {
            if c.is_digit(10) {
                num = num * 10 + c.to_digit(10).unwrap() as i32;
                self.input.next();
            } else {
                break;
            }
        }
        Token::Number(num)
    }
}

// === AST ===
#[derive(Debug)]
enum Expr {
    Number(i32),
    BinaryOp {
        left: Box<Expr>,
        op: Token,
        right: Box<Expr>,
    },
}

// === Parser ===
// Recursive descent parser for expr -> term (+ term)*
// term -> factor (* factor)*
// factor -> number | (expr)
struct Parser<'a> {
    lexer: Lexer<'a>,
    current_token: Token,
}

impl<'a> Parser<'a> {
    fn new(input: &'a str) -> Self {
        let mut lexer = Lexer::new(input);
        let first_token = lexer.next_token();
        Parser {
            lexer,
            current_token: first_token,
        }
    }
    
    fn eat(&mut self, expected: Token) {
        if std::mem::discriminant(&self.current_token) == std::mem::discriminant(&expected) {
            self.current_token = self.lexer.next_token();
        } else {
            panic!("Expected {:?}, got {:?}", expected, self.current_token);
        }
    }
    
    fn parse(&mut self) -> Expr {
        self.expr()
    }
    
    fn expr(&mut self) -> Expr {
        // expr -> term ((+ term)*)
        let mut node = self.term();
        
        while self.current_token == Token::Plus {
            let op = self.current_token.clone();
            self.eat(Token::Plus);
            let right = self.term();
            node = Expr::BinaryOp {
                left: Box::new(node),
                op,
                right: Box::new(right),
            };
        }
        
        node
    }
    
    fn term(&mut self) -> Expr {
        // term -> factor ((* factor)*)
        let mut node = self.factor();
        
        while self.current_token == Token::Star {
            let op = self.current_token.clone();
            self.eat(Token::Star);
            let right = self.factor();
            node = Expr::BinaryOp {
                left: Box::new(node),
                op,
                right: Box::new(right),
            };
        }
        
        node
    }
    
    fn factor(&mut self) -> Expr {
        match &self.current_token {
            Token::Number(n) => {
                let val = *n;
                self.eat(Token::Number(*n));
                Expr::Number(val)
            }
            Token::LParen => {
                self.eat(Token::LParen);
                let node = self.expr();
                self.eat(Token::RParen);
                node
            }
            _ => panic!("Unexpected token: {:?}", self.current_token),
        }
    }
}

// === Interpreter ===
fn eval(expr: &Expr) -> i32 {
    match expr {
        Expr::Number(n) => *n,
        Expr::BinaryOp { left, op, right } => {
            let l = eval(left);
            let r = eval(right);
            match op {
                Token::Plus => l + r,
                Token::Star => l * r,
                _ => panic!("Invalid binary operator"),
            }
        }
    }
}

// === Compiler ===
#[derive(Debug)]
enum OpCode {
    Const(i32),
    Add,
    Mul,
}

fn compile(expr: &Expr, code: &mut Vec<OpCode>) {
    match expr {
        Expr::Number(n) => code.push(OpCode::Const(*n)),
        Expr::BinaryOp { left, op, right } => {
            compile(left, code);
            compile(right, code);
            match op {
                Token::Plus => code.push(OpCode::Add),
                Token::Star => code.push(OpCode::Mul),
                _ => panic!("Invalid op in compile"),
            }
        }
    }
}

// === Virtual Machine ===
fn run(code: &[OpCode]) -> i32 {
    let mut stack = Vec::new();
    for op in code {
        match op {
            OpCode::Const(n) => stack.push(*n),
            OpCode::Add => {
                let r = stack.pop().expect("Stack underflow");
                let l = stack.pop().expect("Stack underflow");
                stack.push(l + r);
            }
            OpCode::Mul => {
                let r = stack.pop().expect("Stack underflow");
                let l = stack.pop().expect("Stack underflow");
                stack.push(l * r);
            }
        }
    }
    stack.pop().expect("Empty stack after execution")
}

// === Main ===
fn main() {
    let input = "2 + 3 * (4 + 5)";
    println!("Input expression: {}", input);
    
    // Parsing
    let mut parser = Parser::new(input);
    let ast = parser.parse();
    println!("AST: {:?}", ast);
    
    // Interpreting
    let result = eval(&ast);
    println!("Interpreted result: {}", result);
    
    // Compiling
    let mut bytecode = Vec::new();
    compile(&ast, &mut bytecode);
    println!("Bytecode: {:?}", bytecode);
    
    // Running VM
    let vm_result = run(&bytecode);
    println!("VM result: {}", vm_result);
}
