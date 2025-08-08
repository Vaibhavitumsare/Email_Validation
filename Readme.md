#Author

VAIBHAVI TUMSARE

# Email Verification Program

This is a simple Python script for validating email addresses based on a set of custom rules. It checks user input for common mistakes and ensures the email meets the required criteria before accepting it as valid.

## Features

- Checks if the email is at least 6 characters long.
- Ensures the email starts with a letter.
- Verifies that there is exactly one '@' symbol.
- Checks if the email ends with either `.com` or `.in`.
- Ensures there are no spaces in the email.
- Disallows uppercase letters in the email address.
- Allows only letters, digits, underscores (`_`), periods (`.`), and the at symbol (`@`).

## Usage

1. **Run the program:**  
   Use any Python interpreter to run the script.

   ```bash
   python email_verification.py
   ```

2. **Enter your email:**  
   The program will prompt you to enter your email address.

3. **Validation:**  
   The program will check the email against the following rules:
   - Must be at least 6 characters long.
   - Must start with a lowercase letter.
   - Must contain exactly one `@` symbol.
   - Must end with `.com` or `.in`.
   - Must not contain spaces.
   - Must not contain uppercase letters.
   - Can contain only lowercase letters, digits, underscores (`_`), periods (`.`), and the at symbol (`@`).

4. **Result:**  
   The program will print whether the email is valid or provide the reason why it is invalid.

## Example

```
enter your email: test.email@domain.com
email is valid
```

## Code

```python
k, j = 0, 0
email = input("enter your email: ")
if len(email) >= 6:
    if email[0].isalpha():
        if ("@" in email) and (email.count("@") == 1):
            if (email[-4] == ".") ^ (email[-3] == "."):
                for i in email:
                    if i.isspace():
                        k = 1
                    elif i.isalpha():
                        if i == i.upper():
                            j = 1
                    elif i.isdigit():
                        continue
                    elif i == "_" or i == "." or i == "@":
                        continue
                    else:
                        print("email must contain only letters, digits, underscores, @ etc")
                if k == 1:
                    print("email must not contain spaces")
                if j == 1:
                    print("email must not contain uppercase letters")
                else:
                    print("email is valid")
            else:
                print("email must end with .com or .in")
        else:
            print("email must contain exactly one @ symbol")
    else:
        print("email must start with a letter")
else:
    print("email must be 6 characters long")
```

## License

This project is free to use for educational purposes.
