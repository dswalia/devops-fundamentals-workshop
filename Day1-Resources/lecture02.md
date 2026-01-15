# Unix Philosophy and Linux part 1

> - Ubuntu is the modern, open source operating system on Linux.
> 
> - Linux is a Unix derived kernel. 

## Terms to know
- terminal
- command line interface (CLI)
- shell
- bash
- shebang

## Unix Philosophy
> "The Art of Unix Programming" by Eric Steven Raymond

- Everything is a file

  ### navigating the directory tree
    ```
    pwd
    cd
    ls -al
    ```
  ### terminal session and kinds of users
    ```
    sudo su
    exit
    date
    df -h
    ```

  ### manipulating files and directories
    ```
    touch
    rm
    mv
    cp
    mkdir
    rmdir
    ```

  ### status information and help
    ```
    whoami
    hostname -I
    which
    --help
    man
    apropos
    ```

- write programs to work together

  ### I/O redirection
    ```
    # >, <, >>, |
    ls > myfile.txt
    cat < myfile.txt | grep -e *.txt
    echo "myname" >> myfile.txt
    ```
## References
- "How Linux Works", 3rd Edition by Brian Ward
- "The Linux Command Line", 2nd Edition by William E. Shotts, Jr.
- "The Art of Unix Programming" by Eric Steven Raymond
  - digitally available at university library
    - cp. https://www.ub.ovgu.de/ub/en/Literature+Search/Notes+for+accessing+eRessources/Specific+notes+for+publisher+offers-p-2004.html

- Filesystem Hierarchy Standard
  - https://refspecs.linuxfoundation.org/fhs.shtml

- test your knowledge
  - https://linuxjourney.com/
    - "Grasshopper: Command Line"
      - Quiz
    - "Grasshopper: Text-Fu"
      - Quiz
