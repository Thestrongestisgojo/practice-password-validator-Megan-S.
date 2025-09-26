# practice-password-validator-Megan-S.

const readlineSync = require('readline-sync');

// Function to check if the password is valid
function isValidPassword(password) {
    let hasUppercase = false;
    let hasNumber = false;

    // Check each character in the password
    for (let i = 0; i < password.length; i++) {
        let char = password[i];
        if (char >= 'A' && char <= 'Z') {
            hasUppercase = true;
        }
        if (char >= '0' && char <= '9') {
            hasNumber = true;
        }
    }

    // Check all requirements
    if (password.length >= 8 && hasUppercase && hasNumber) {
        return true;
    } else {
        return false;
    }
}

// Prompt the user for a password until it is valid
let password;
do {
    password = readlineSync.question("Enter a password: ");
    if (!isValidPassword(password)) {
        console.log("Password does not meet requirements. Try again.");
    }
} while (!isValidPassword(password));

console.log("Success! Your password meets all requirements.");
