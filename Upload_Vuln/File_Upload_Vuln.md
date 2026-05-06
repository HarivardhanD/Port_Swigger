

# SSH CONNECTING

- Using windows , i connected to my linux
- Started with ` ping kali_ip `
- Worked
- Then realized ssh was disable on kali so i did ` sudo systemctl start ssh `
- ` sudo systemctl status ssh `
- Then Using windows terminal -->    ` ssh kali@kali_ip ` 
- Hence connected

# FILE UPLOAD VULNERABILITY


- File upload vulnerabilities are when a web server allows users to upload files to its filesystem without sufficiently validating things like their name, type, contents, or size

- Server sends the static file to the browser as it is
- Server sends the output of executable files after executing it in the server

- A web shell is a malicious script that enables an attacker to execute arbitrary commands on a remote web server simply by sending HTTP requests to the right endpoint. 



1. `I uploaded image --> right clicked the image --> open image in new tab --> This gave me the path in the url where image was uploaded` 

- When submitting HTML forms --> website uses ` content-type : application/x-www-form-urlencoded `
- But for uploading pdf / images we need --> ` content-type : multipart/form-data `

- Sometimes server only checks and trusts the `content-type : images/jpeg `. But this can be dangerous as the file might be different and in burp we can change the `content-type` as per our requirenments. So server should check both content-type as well as the file-name extension

2.  Changing the `content-type :` in burp to `image/jpeg` while uploading the `script.php` might work if server validates via only the `content-type`

- First line of defense --> Making sure user cant upload malicious files
- Second line of defense --> Even if uploaded , server should not be able to execcute it 

- The loc where user file is uploaded will have more stricter control than other loc, so if user can upload their files in other place there aare chance that server will execute it .

- Web servers often use the `filename` field in `multipart/form-data` requests to determine the name and location where the file should be saved. 


### Practitioner lab --> web shell upload + path traversal

- The application allowed file uploads to `files/avatars`, but this directory did not execute PHP files
- Direct upload of a .php file failed to achieve code execution due to server restrictions.
- To bypass this, a path traversal sequence (../) was injected into the filename to escape the avatars directory.
- Since `../` was filtered, it was URL-encoded (e.g. %2e%2e%2f) to bypass validation.
- This caused the file to be stored in a higher directory (e.g. /files/), where PHP execution was enabled.
- Accessing the file via a normalized path (/files/avatars/../script.php) resulted in successful execution.


- One way of mitigation is `Blacklisting` file extensions , but the problem with this is `USERS CAN USE DIFFERNT NAME FOR SAME EXTENSION`   
    - EX : If `.php` is blacklisted , then users can use `.php5`

- Servers have its own `.config` files which have security measures and normally u cant access it , but if server if misconfigured u can upload ur own `.config` file


- On apache server `.htaccess` is a setting file

- `.htaccess` can :
    - It can change:
        - how files behave
        - what gets executed
        - access rules


- `BLACKLIST` --> BLOCKING
- `WHITELIST` --> ALLOWING
- `.htaccess` is available only for apache and u can only modify this if `allowoverride` option is set to `on`, else u cannot modify the config.
- For `nginx server` this `htaccess` does not work , because `nginx` does not read from `htaccess`


- I did another lab : `webshell upload for blacklist bypass`:
    - Here i uploaded `.php` but it did not accept it
    - Then i uploaded `.php5` and it was uploaded and not executing
    - Then in burp i intercepted the POST and then send it to repeatrer and got its resonse where i found it used  `apache` server
    - `Apache` server has a `.htaccess`file which executes files only if it has mapping 
    - This made me realize that files dont execute because of extension , but executes because this mapping exists inside the server
    - Then in the `post/upload`i uploaded the `filename` as `.htaccess` and then `content-type` to `plain/text` and then in the body wrote the code `AddType application/x-httpd-php .llll` [ `.htaccess uses plain text`]

    - This code with `.llll` made sure server interpret that extension as php and execute, because applicat8ion does not allow php files .
    - So i mapped that `.php` with `.llll` and tricked the server
    - Part here is , i did not know if `.htaccess` is in /upload or no , it was just trial and error ( black boc testing )
    - Then it accepted `.htaccess`. Also, we can upload ,`.htaccess` only can be uploaded if `allowoverride` option is turned `on`
    - After i got positive response for this, i uploaded `script.llll` and then server accepted and executed it .
    - Then in `burp-response` i right clicked and chose `open in browser` , copied the link and pasted iin browser, hence got the solution 


- `Bypass is not about uploading .php. It’s about making the server treat your file as PHP. `



- Obfuscating File extensions for file upload Vuln :
    - TYPE 1 : `CASE INSENSITIVITY`
        - `exploit.pHp`
        - What happens:
            - Validation code checks: “Is extension .php?”
            - It compares strictly → .pHp ≠ .php → allowed
            - Later, server (not case-sensitive) treats it as .php → executes it

        -  Result: `malicious code runs`

    - TYPE 2 : `MULTIPLE EXTENSIONS`
        - `exploit.php.jpg`
        - WHAT HAPPENS:
            - Validator might check only last extension → .jpg → safe
            - Server might check first extension or scan whole name → sees .php

        - `Same file, different logic → bypass`

    - TYPE 3 : `TRAILING CHARACTERS`
        - `exploit.php.`
        - Trick:
            - Validator sees .php. → not .php → allows it
            - Server trims the trailing dot → becomes .php

        - `File becomes executable later`

    - TYPE 4 : `URL ENCODING`
        - File: `exploit%2Ephp`
        - `(%2E = .)`
        - Trick:
            - Validator sees: no .php → allows
            - Server decodes %2E → becomes .php

        - `Hidden extension revealed later`


    - TYPE 5 : `NULL BYTE TRICK`
        - `exploit.asp%00.jpg`
        - `(%00 = null byte)`
        - Trick:
            - Validator sees .jpg → allows
            - Low-level system stops reading at %00 → sees .asp
            - Because `null byte` means `end of file`

        - `File treated as executable .asp`

    - TYPE 6 : `REMOVING DANGEROUS EXTENSIONS BADLY`
        - File: `exploit.p.phphp`
            - If server removes .php once: `exploit.p.php`
            - Still ends with .php → still dangerous

    - TYPE 7 : `UNICODE TRICK`
        - Step 1: Attacker sends weird bytes
            - `exploit\xc0\xaephp`
            - These bytes (\xC0\xAE) are: invalid / unusual UTF-8 sequences but sometimes interpreted as a dot (.)

        - Step 2: Validation stage
            - The validator: Reads filename as UTF-8 string
            - Sees: weird characters, not a dot

            - So: It does NOT detect .php
            - File is allowed

        - Step 3: Later processing (conversion)

            - Now another component: Converts filename to ASCII or normalizes Unicode
            - During this: `\xc0\xae  →  .`

        - So filename becomes: `exploit.php` --> hence dangerous


### THESE ARE JUST SMALL SELECTION FOR OBFUSCATING THE FILE UPLOAD
- WHY DOES OBFUSCATION WORK ?
    - This all happens because of inconsistent parsing:
        - `Validation`	Uses one rule (case-sensitive, no decoding, simple split)
        - `Execution`	Uses another rule (case-insensitive, decoding, trimming, OS-level parsing)
    - `When these rules don’t match → attacker wins`


- Proper Defense for `OBFUSCATION` (important)
    - To prevent this:
        - Normalize filenames before validation
        - Convert to lowercase
        - Decode URL encoding
        - Remove trailing characters
        - Use whitelisting (allow only safe types like .jpg)
        - Validate using MIME type + file content, not just extension
        - Store uploads outside executable directories
        - Rename files to random names

- `Upload tricks help you get the file in, but the real win is what you can make the server do with it afterward.`

- PolyGlot web shell upload :
    - Here i tried to upload .php, but did not work
    - i realized that file header ( magic number was being checked)
    - So i first uploaded the .jpg file.
    - IN burp-suite, right below the body of .jpg , i pasted my php script and then sent it to server
    - Hence this worked
    - Because --> the body of the contents ( head ) displayed image and below the image i had my script which was ignored and hence executed by the 
    

- `EXIFTOOL` --> EX: exiftool meow.png --> This gives us data about the data ( metadata of meow.png)