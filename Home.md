Welcome to the stm32f0-discovery-basic-template wiki!

The line endings were inconsistent in this repository.

To convert all line endings to LF from CRLF, I used the following command:

```
find . -type f -exec dos2unix -k -s -o {} ';'
```

To remove trailing whitespace, I executed this:

```
find . -type f -not -path "./.git/*" -exec sed -i 's/[ \t]*$//' "{}" ';'
```

In retrospect, it would have been better to include "-not -path..." in the first command also.

References:  
[1] http://stackoverflow.com/questions/14372645/convert-dos2unix-line-endings-for-all-files-in-a-directory  
[2] http://stackoverflow.com/questions/4438306/how-to-remove-trailing-whitespaces-with-sed  
[3] http://stackoverflow.com/questions/4210042/exclude-directory-from-find-command/15736463#15736463  
