The method that finds large primes to set as p and q is called largePrime.  It uses randomization to generate a BigInteger and utilizes an implementation of the Miller-Rabin test for primality to determine if the number has a high probability of being prime.  If so that number is returned.

The method publicKeyGen is used to calculate e.  This method uses a candidate e which is calculated using the method’s input of ϕ(n).  ϕ(n) is also known as the totient.  While the candidate e is less than the totient, this method checks the greatest common divisor of the two.  If that common divisor is 1 the candidate e is returned as the key, otherwise the test repeats with an incremented e until a satisfactory public key is found.

The method for generating d is called modinv, which is a method build into the BigInteger class and uses both e and the totient as input.  This method uses an extended Euclidean algorithm to calculate the modular multiplicative inverse, in this case, of the input e.

The method get_plaintext reads in from a file the plaintext that is meant to be encrypted using this program.  If the total length of this plaintext is not evenly divisible by 3, this method will add ‘A’ characters to the end of the plaintext for the purpose of getting adequate trigraph values from blocks in another method.

The method get_ciphertext is analogous to the get_plaintext method except it simply reads in and displays the ciphertext from the file that it is stored in.

The method encryption is used to turn an input plaintext into ciphertext.  This method calculates a trigraph based on blocks of the plaintext.  Each of the blocks are an in-order substring of the plaintext.  For each of the plaintext blocks that are generated, the corresponding block’s trigraph value is calculated and output to the terminal, and the encrypted ciphertext block is calculated by taking the trigraph to the power of e mod n.  This encrypted ciphertext block is then appended to the running entity of the entire ciphertext, which is then output after all plaintext blocks have been processed in this way.

The decryption method is similar to the encryption method in most ways other than the generation of quadgraph values rather than trigraph values. 

The write_to_file method opens a filestream for output and writes the ciphertext or plaintext output to the destination file.