# Welcome to the IFS wiki!
This set of documentation aims to make it easy to get set up and running with the Immediate Feedback System. Here you will also find information on building and integrating tools into IFS.

# Installing IFS
Note that the IFS is under active development, and is largely written in NodeJS. This section will help you get a basic server installed. See the page on [running IFS](https://github.com/ian-james/IFS/wiki/Running-IFS) for configuration instructions.

This wiki assumes that IFS will be working on a Debian-based server, though it should work on other GNU/Linux servers.

## System Requirements
1 GB of RAM recommended?

## Dependencies
### Basic Dependencies
 * npm (4.0.3)
 * Node (6.9.4)
 * MySQL (14.14 Distrib 5.7.17)
 * Redis Server (v3.2.1)
 * Java 8

### Core functionality dependencies
 * Libreoffice (for binary/xml document handling)

### Tool dependencies
 1. Spell checking
    * pyHunspell

      ```
      sudo apt install hunspell  # or equivalent
      sudo -H pip install --upgrade hunspell
      ```

 2. Grammar checking
    * Language Tool python wrapper

      ```
      sudo -H pip install --upgrade 3to2
      sudo -H pip install --upgrade language-check
      ```

 3. Word Cloud
    * Python Natural Language Processing Toolkit

      ```
      sudo -H pip install --upgrade nltk
      sudo -H pip install --upgrade numpy
      ```

 4. Programming tools
    * valgrind

      ```
      sudo apt install valgrind
      ```

    * cppCheck

      ```
      sudo apt install cppcheck
      ```

# Hacking
## Adding tools
See the pages on [creating](https://github.com/ian-james/IFS/wiki/Creating-tools) and [integrating](https://github.com/ian-james/IFS/wiki/Integrating-tools) tools.
