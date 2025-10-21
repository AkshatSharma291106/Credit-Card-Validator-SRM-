# Credit Card Validator (Luhn Algorithm)

## Overview
A C++ implementation of the **Luhn Algorithm** used to validate credit card numbers. This is the same algorithm used by major credit card companies to verify the validity of card numbers.

## 📁 Files
- **Source Code:** `luhnalgo.cpp`
- **Documentation:** `README.md`

## 🔍 How the Luhn Algorithm Works

### Step-by-Step Process:
1. **Starting from the rightmost digit**, double every second digit
2. **If doubling results in a two-digit number**, sum the individual digits
3. **Sum all digits** (both doubled and unchanged)
4. **Check if total sum is divisible by 10**
   - If divisible by 10 → **Valid card number**
   - If not divisible by 10 → **Invalid card number**

### Example Validation:
For card number: `79927398713`

```
Original: 7  9  9  2  7  3  9  8  7  1  3
Double every 2nd from right: 
        7  18 9  4  7  6  9  16 7  2  3
Sum digits: 7+(1+8)+9+4+7+6+9+(1+6)+7+2+3 = 70
70 ÷ 10 = 7 (remainder 0) → VALID
```

## 💻 Code Structure

### Key Functions:

#### 1. `getdigits(int number)`
```cpp
int getdigits(const int number){
    return number%10 + (number/10 % 10);
}
```
- **Purpose:** Sums the digits of a number
- **Example:** `getdigits(15)` returns `1 + 5 = 6`

#### 2. `sumodddigits(string cardnumber)`
```cpp
int sumodddigits(const string cardnumber){
    int sum=0;
    for(int i = cardnumber.size()-1; i>=0; i-=2){
        sum += cardnumber[i]-'0';
    }
    return sum;
}
```
- **Purpose:** Sums digits at odd positions (from right)
- **Process:** Starts from rightmost digit, moves left by 2 positions

#### 3. `sumevendigits(string cardnumber)`
```cpp
int sumevendigits(const string cardnumber){
    int sum=0;
    for(int i = cardnumber.size()-2; i>=0; i-=2){
        sum += getdigits((cardnumber[i]-'0') * 2);
    }
    return sum;
}
```
- **Purpose:** Doubles and sums digits at even positions
- **Process:** Doubles each digit, then sums individual digits of result

#### 4. `main()`
- Handles user input
- Combines odd and even digit sums
- Validates final result

## 🚀 Usage

### Compilation:
```bash
g++ luhnalgo.cpp -o luhnalgo
```

### Execution:
```bash
./luhnalgo
```

### Example Output:
```
enter a credit card number # 378282246310005
378282246310005 is valid
```

## ✅ Valid Test Card Numbers

The program includes these valid test numbers:
- `374245455400126`
- `378282246310005`
- `5011054488597827`
- `6250941006528599`

## 🎯 Key Features

- **String-based processing** for handling large card numbers
- **Efficient digit manipulation** using ASCII conversion
- **Modular design** with separate functions for each step
- **Input validation** through the Luhn algorithm

## 🔧 Technical Details

- **Algorithm:** Luhn Algorithm (Mod 10 Algorithm)
- **Input:** Credit card number as string
- **Output:** Validation result
- **Time Complexity:** O(n) where n is card number length
- **Space Complexity:** O(1)

## 📊 How It Works Internally

1. **Character to Integer Conversion:**
   ```cpp
   cardnumber[i] - '0'  // Converts '5' to 5
   ```

2. **Right-to-Left Processing:**
   - Starts from the last digit
   - Processes every second digit

3. **Digit Summing Logic:**
   - Odd positions: Direct sum
   - Even positions: Double → Sum digits → Add to total

## 🛡️ Practical Applications

- Credit card validation in e-commerce systems
- Payment gateway integrations
- Form validation in web applications
- Financial software development

## ⚠️ Limitations

- Only validates number format, not card existence
- Doesn't check card type (Visa, MasterCard, etc.)
- No expiration date or CVV validation

This implementation provides a solid foundation for credit card validation that can be integrated into larger financial applications.
