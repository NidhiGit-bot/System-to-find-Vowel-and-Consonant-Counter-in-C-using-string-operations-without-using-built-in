# System-to-find-Vowel-and-Consonant-Counter-in-C-using-string-operations-without-using-built-in
Design a program  to find Vowel and Consonant Counter in C using string operations without using built in
#include <stdio.h>

int main() {
    char str[200];
    int i = 0, vowels = 0, consonants = 0, digits = 0, spaces = 0, special = 0;

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

   
    while (str[i] != '\0') {
        char ch = str[i]; 

        
        if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' || 
            ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U') {
            vowels++;
        }
       
        else if ((ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z')) {
            consonants++;
        }
        
        else if (ch >= '0' && ch <= '9') {
            digits++;
        }
       
        else if (ch == ' ') {
            spaces++;
        }
     
        else {
            special++;
        }
        i++; 
    }

  
    printf("Vowels: %d\n", vowels);
    printf("Consonants: %d\n", consonants);
    printf("Digits: %d\n", digits);
    printf("Spaces: %d\n", spaces);
    printf("Special Characters: %d\n", special);

    return 0;
}
