The Caesar Cipher is an encryption/decryption method that shifts the alphabet.  For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A.  To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken.

Source code screenshot:

![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_6/Screenshots/code-snapshot.png)

First set the encryption function. It shifts uppercase and lowers case letters by the key entered it does this for respective cases Second set the decryption function. It does the same as the encryption function just in reverse. Then make the menu option that runs on a while loop till the user enters Q or q(by setting this option to the run value) Option 1 prompts the user to enter text and a key for encryption and 2 does the same for decryption.

Output screenshot:

![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_6/Screenshots/output.PNG)

The user side has a menu prompting to encrypt decrypt or quit. Quit quits the other 2 prompts for text and a key, and encrypt or decrypt respectively.