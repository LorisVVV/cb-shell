# Create a shell in rust
As intent to teach myself the rust langage I've built a windows shell in rust. Here's how I did it.

## Listing all the step
So to have a good idea of the things to do we must list everything a shell do. It surprisingly quite simple if we want to stick to a really basic one. 
A shell is basically a constant while loop that constantly do those steps:
    1. Ask for a prompt
    2. Get the prompt
    3. Execute the prompt

We're gonna start by the most easy parts.

## 1. Ask for a prompt
Asking for a prompt is quite easy it's just a print of an arrow. Tho we can also add the current directory to the display.

## 2. Get the prompt
Getting the prompt is also quite an easy part, first we are reading the line. Then we trim the input to get rid of the unused space character as we gonna split the input between each space. 
To split the character it would be to easy to just split it with the space charater... We are gonna handle the " character. So we are getting each char as a byte, then we gonna create a flag to know if we are inside a "". When we have a " we are checking is the flag is up, if it is we gonna add the word to the list of word, if it's not we are gonna raise it. If we encounter a space char we are also checking if the flag is up. If it's not we add the word to the list and if it's not we are adding the char to the word like with every other char

## 3. Execute the prompt
Executing the prompt is the complicated part. There is two type of program we are executing, the builtins and the external programs.

### Builtins
Builtins are all the little command shipped with your shell, such ad cd, ls and etc...
I personally choose to do cd, ls, exit and a command to wrap cmd.exe to get a little cheat to make everything work if an error occur in the shell. 
