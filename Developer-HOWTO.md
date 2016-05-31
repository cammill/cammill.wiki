### Working with git

* update the source code to the latest git version:

  run ```make pull``` in the ```cammill/``` directory. This does a ```git pull --rebase```.

* Create a new release:

  * create a tag and push the tag to origin:
    ```bash
    git tag -a v0.9.3
    git push origin v0.9.3
    ```

    This will trigger the Travis CI upload mechanism.

  * Goto https://github.com/cammill/cammill/releases and edit release notes.

* Checkout structure:

  To automate the update of the wiki and html pages via Makefile checkout the repos as follows:
  ```bash
  git clone https://github.com/cammill/cammill.git
  cd cammill
  git clone http://github.com/cammill/cammill.wiki.git
  git clone https://github.com/cammill/cammill.github.io.git
  ```