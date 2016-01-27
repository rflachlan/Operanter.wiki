1. Download Operanter.jar from Github: [https://github.com/rflachlan/Operanter](https://github.com/rflachlan/Operanter)

2. Save to a folder on the Desktop (we use a folder called Operanter). This will help keep all the data and database files from clogging up the Desktop, which can sometimes make it impossible to access the scripts necessary to open the webcam and Operanter without a keyboard.

3. Make an executable bash script on the Desktop to open Operanter.

  * Create the file.  
    ```
    cd Desktop
    sudo nano Operanter.sh
    ```

  * Fill the file with this text:
    ```
    #!/bin/bash
    cd Operanter
    sudo java -jar Operanter.jar
    ````

  * Save.

  * Make the file executable.
    ```
    sudo chmod 755 Operanter.sh
    ```