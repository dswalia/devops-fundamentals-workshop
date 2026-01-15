# Unix Philosophy and Linux part 2

- Avoid hand-hacking; write programs to write programs when you can.

  ### package manager
    ```
    apt list --installed
    apt list --upgradeable
    apt update
    apt upgrade
    apt install nginx
    apt remove nginx
    apt purge nginx
    ```
  ### text transformation
    ```
    sed "p" myfile.txt
    sed "s/regexp/replacement/" myfile.txt
    ```

- Mixing languages is better than writing everything in one, if and only if using only that one is likely to overcomplicate the program.
- Whenever possible, prototype in an interpreted language before coding C.

  ### python
    ```
    python --version
    print("hello")
    
    import os
    os.getcwd()
    os.mkdir("sample")
    os.listdir()
    os.rmdir("sample")
    os.system("ls")
    exit()
    ```
## References
- "How Linux Works", 3rd Edition by Brian Ward
- "The Linux Command Line", 2nd Edition by William E. Shotts, Jr.
  - digitally available at university library
    - cp. https://www.ub.ovgu.de/ub/en/Literature+Search/Notes+for+accessing+eRessources/Specific+notes+for+publisher+offers-p-2004.html

- "A Byte of Python" by C. H. Swaroop
  - https://github.com/swaroopch/byte-of-python/releases/download/v626b3e2cc7219e143b7004c0dbf00e1c542e2463/byte-of-python.pdf

- https://docs.python.org/3/index.html
