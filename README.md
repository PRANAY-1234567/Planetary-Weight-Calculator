# Weight Calculator on Different Planets (Java)

## 📌 Overview

This Java program calculates the weight of an object on different planets based on its weight on Earth.

It uses different gravitational factors for Mercury, Venus, Jupiter, and Saturn to calculate the corresponding weight on each planet.

## 🛠️ Technologies & Concepts Used

- Java
- Classes and Objects
- Main Method
- Scanner Class
- User Input
- Variables and Data Types (`double`)
- Arithmetic Operators
- Output Statements (`System.out.println()`)

## 💻 Source Code

```java
class WeightsOnPlanets {
    public static void main(String[] args) {
        java.util.Scanner inp = new java.util.Scanner(System.in);

        System.out.print("Enter the weight of object on Earth :");
        double we = inp.nextDouble();

        double wm, wj, ws, wv;

        wm = we * 0.4;
        wv = we * 0.9;
        wj = we * 2.5;
        ws = we * 1.1;

        System.out.println("Weight on Mercury :" + wm);
        System.out.println("Weight on Venus   :" + wv);
        System.out.println("Weight on Jupiter :" + wj);
        System.out.println("Weight on Saturn  :" + ws);
    }
}
```

## ⚙️ How It Works

1. The program asks the user to enter an object's weight on Earth.
2. The `Scanner` class accepts the weight as input.
3. The entered value is stored in a `double` variable.
4. The program calculates the weight on different planets using gravitational factors.
5. The calculated weights are displayed using `System.out.println()`.

## 🪐 Calculation Formula

| Planet | Gravitational Factor | Formula |
|---|---:|---|
| Mercury | 0.4 | Earth Weight × 0.4 |
| Venus | 0.9 | Earth Weight × 0.9 |
| Jupiter | 2.5 | Earth Weight × 2.5 |
| Saturn | 1.1 | Earth Weight × 1.1 |

## ▶️ Sample Output

```text
Enter the weight of object on Earth : 60
Weight on Mercury :24.0
Weight on Venus   :54.0
Weight on Jupiter :150.0
Weight on Saturn  :66.0
```

## 📚 Learning Outcomes

- Understanding Java user input using the Scanner class.
- Working with variables and the `double` data type.
- Performing arithmetic calculations.
- Using mathematical formulas in Java.
- Displaying calculated results.

## 🚀 How to Run

1. Install Java JDK on your system.
2. Save the source code as `WeightsOnPlanets.java`.
3. Open the terminal in the file directory.
4. Compile the program:

   ```bash
   javac WeightsOnPlanets.java
   ```

5. Run the program:

   ```bash
   java WeightsOnPlanets
   ```

## 👨‍💻 Author

Pranay Jadhao
