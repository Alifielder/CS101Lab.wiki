******"The Caesar Cipher is an encryption/decryption method that shifts the alphabet.  For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A.  To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken.  http://en.wikipedia.org/wiki/Caesar_cipherWe need you to write a utility that EncodesandDecodes a Cipher.  The Rules.•The main program loop should ask the user if they want to.o1. Encode a stringo2. Decode a string. Quit•If the user chooses anything other than 1, 2, or Q, they get an error and it tries again.•If they want to encrypt a word or sentence, ask for the phrase and then ask for the # to shift by, once you encrypt the string, output the result to the user.•If they want to decrypt a word or sentence, ask for the string and the # of to shift by.  Then display the decrypted string to the user.•Go back to the main menu until they select quit."******

[Screenshot 1 (Source Code)](https://1drv.ms/u/s!AliB3lTCgkilg4xQhKps1UKTGE2d5Q?e=x3EtG8)
* I imported the string function first.
* Encrypt function: Used string_text and int_key as parameters. Made an empty string for the encrypted version. For loop for the string_text to take the chr() of the ord() of the i, adding the "shift" int_key. 
* Decrypt function: Repeated the same as Encrypt^
* Input function: Ask the user for the choice from the main menu
* Menu: Show the user their options
* Main: Used the same code from the assignment page on Canvas
* Called Main()
[Screenshot 2(Output)](https://1drv.ms/u/s!AliB3lTCgkilg4xQhKps1UKTGE2d5Q?e=VsgjlW)
