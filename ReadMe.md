# Postfix++ Calculator (JavaScript / Web)

## Overview
This project is a web-based postfix (Reverse Polish Notation) calculator implemented using JavaScript. It allows users to evaluate mathematical expressions, assign values to variables, and visualize the internal stack state during computation.

The application extends traditional postfix calculators by supporting variable storage (A–Z) and dynamic evaluation, making it both an educational and functional tool.

---

## Features

- 🧮 Postfix expression evaluation  
- ➕ Arithmetic operations:
  - Addition (+)
  - Subtraction (-)
  - Multiplication (*)
  - Division (/)  
- 🔤 Variable support (A–Z)  
- 🧠 Variable assignment using `=`  
- 📦 Stack-based computation model  
- 📊 Live display:
  - Result  
  - Stack contents  
  - Variable values  
- ⚡ Real-time evaluation via UI  

---

## Technologies Used

- JavaScript (ES6)  
- HTML5  
- DOM manipulation  

---

## How It Works

The calculator uses a **stack-based evaluation system**:

1. The input is split into tokens  
2. Each token is processed sequentially:
   - Numbers → pushed to stack  
   - Variables → stored or retrieved  
   - Operators → pop values and compute  
   - Assignment (`=`) → store values in variables  

3. The final result is displayed along with:
   - Current stack state  
   - Variable values  

---

## Example Usage

### Basic Calculation

5 3 +
Result: 8


### Using Variables

A 5 =
A 3 +
Result: 8


2. Enter a postfix expression in the input box  
3. Click **Evaluate**  
4. View:
   - Result  
   - Stack  
   - Variables  

---

## How to Run

1. Open the file: index.html

## Key Learnings

- Implemented stack-based algorithms  
- Designed expression parsing logic  
- Managed application state using JavaScript  
- Built interactive UI with DOM updates  
- Handled error cases in user input  

---

## Known Issues

- Limited input validation  
- No support for advanced operations (e.g. power, functions)  
- Division by zero not handled explicitly  

---

## Future Improvements

- Add more operators (power, modulus)  
- Improve error handling  
- Add keyboard input support  
- Enhance UI design  
- Support infix-to-postfix conversion  

---